# Capítulo 2: Números, fórmulas y trampas de precisión

En el capítulo anterior sumaste dos enteros pequeños y todo salió limpio. En matemáticas e ingeniería, el problema empieza cuando el código **sí compila y sí imprime un número**, pero ese número es falso.

La idea central de este capítulo cabe en una línea:

> En el papel calculas en $\mathbb{R}$ (continuo, infinito, exacto). La computadora calcula en $\mathbb{F}$ (finito, discreto, redondeado). **Programar bien es saber dónde se abre la brecha entre ambos, y Rust te obliga a mirarla de frente.**

## 1. La brecha entre $\mathbb{R}$ y la aritmética de máquina

Las computadoras modernas representan los reales con el estándar **IEEE 754**, que define un conjunto finito de números de máquina $\mathbb{F}$ caracterizado por tres parámetros:

- Una base $\beta$ (en hardware moderno, $2$).
- Una precisión $p$: número de dígitos binarios de la mantisa.
- Un rango de exponentes $[e_{\min}, e_{\max}]$.

Cualquier real $x \notin \mathbb{F}$ debe aproximarse por un número de máquina $fl(x)$ con error relativo acotado:

$$
\frac{|fl(x) - x|}{|x|} \le \varepsilon
$$

donde $\varepsilon$ es el **épsilon de máquina**: la cota superior del error de redondeo unitario. Rust lo expone como constante del propio tipo —la teoría llega a tu editor sin que tengas que buscarla en un libro de análisis numérico—:

```rust
fn main() {
    println!("ε (f32) = {:.3e}", f32::EPSILON); // 1.192e-7  (p = 24 bits)
    println!("ε (f64) = {:.3e}", f64::EPSILON); // 2.220e-16 (p = 53 bits)
}
```

Estos números tienen lectura directa: `f64` guarda unas $16$–$17$ cifras decimales significativas; `f32`, unas $7$. Si tu modelo físico necesita más exactitud que eso, ningún lenguaje te salva; si necesita menos, hay rendimiento sobre la mesa (sección 5).

## 2. Propiedades que das por sentadas… y dejan de serlo

En $\mathbb{R}$ la suma es asociativa: $(a + b) + c = a + (b + c)$. En $\mathbb{F}$, **no**. El orden de las operaciones cambia el resultado:

```rust
fn main() {
    let a: f64 = 1e16;
    let b: f64 = 1.0;
    let c: f64 = -1e16;

    println!("(a + b) + c = {}", (a + b) + c); // 0.0
    println!("a + (b + c) = {}", a + (b + c)); // 1.0
}
```

¿Qué pasó? Al calcular $a + b = 10^{16} + 1$, el $1$ queda más allá de los 53 bits de mantisa y **se pierde**: $fl(10^{16} + 1) = 10^{16}$. Después cancelar con $c$ deja $0$. En el otro orden, $b + c = 1 - 10^{16}$ se representa con buena precisión *relativa*, y la resta final recupera el $1$.

**Lección ingenieril:** en simulaciones largas (integración de EDOs, acumulaciones de series, promedios móviles), el orden de las operaciones no es estilo: es estabilidad. Regla práctica: **suma primero los valores de menor magnitud** (ordena antes de acumular, o usa compensación tipo Kahan si el error importa).

## 3. Desbordamiento entero: cuando el reloj da la vuelta

Los tipos enteros tienen rango finito:

| Tipo | Tamaño | Rango |
|---|---|---|
| `i8` | 8 bits | $-128$ a $127$ |
| `i16` | 16 bits | $-32{,}768$ a $32{,}767$ |
| `i32` | 32 bits | $-2^{31}$ a $2^{31}-1$ |
| `i64` | 64 bits | $-2^{63}$ a $2^{63}-1$ |
| `u8` a `u128` | 8 a 128 bits | $0$ a $2^n - 1$ (sin signo) |

Si intentas guardar $255 + 1$ en un `u8`, C/C++ producen *comportamiento indefinido* (un bug que ni siquiera es reproducible). Rust toma partido según el modo de compilación:

- **Debug** (`cargo run`): la operación desbordada entra en pánico. Duele, pero el fallo ocurre *en el momento exacto* en que se rompió la hipótesis de rango.
- **Release** (`cargo build --release`): la operación envuelve (*wrap*) en complemento a dos, como en C. Rápido, y por eso mismo debes decidir conscientemente si tu código depende de ello.

Para decidir sin ambigüedad, el lenguaje ofrece cuatro variantes explícitas de cada operación:

```rust
fn main() {
    let max = i32::MAX; // 2_147_483_647

    // 1. checked_*: devuelve Option. None si hay desbordamiento.
    println!("checked_add     => {:?}", max.checked_add(1));      // None

    // 2. saturating_*: se queda en el límite del rango.
    println!("saturating_add  => {}", max.saturating_add(1));     // 2147483647

    // 3. wrapping_*: envuelve en complemento a dos (comportamiento de C).
    println!("wrapping_add    => {}", max.wrapping_add(1));       // -2147483648

    // 4. overflowing_*: tupla (resultado, hubo_desborde). Para bajo nivel.
    println!("overflowing_add => {:?}", max.overflowing_add(1));  // (-2147483648, true)
}
```

Elegir cuál usar es una decisión de dominio, no de sintaxis:

- ¿Contador de muestras donde perder una vuelta significa datos corrompidos? → `checked_add` y rechazar el lote.
- ¿Brillo de un píxel `u8` al que sumas exposición? → `saturating_add`: un blanco sobreexpuesto debe seguir siendo blanco (255), no volverse negro (0).
- ¿Hash o aritmética modular deliberada? → `wrapping_add`.

## 4. Punto flotante: `f32`, `f64` y la catástrofe de la cancelación

Rust tiene dos tipos nativos:

- **`f32`** (precisión simple, 32 bits): 1 bit de signo, 8 de exponente, 23 de mantisa.
- **`f64`** (precisión doble, 64 bits): 1 bit de signo, 11 de exponente, 52 de mantisa.

El error clásico del análisis numérico es la **cancelación catastrófica**: restar dos números de máquina muy cercanos borra los dígitos significativos y deja al resultado dominado por el ruido de redondeo de los operandos. El ejemplo canónico es la derivada por diferencias finitas,

$$
f'(x) \approx \frac{f(x+h) - f(x)}{h},
$$

aplicada a $f(x) = x^2$ en $x = 1$ (donde $f'(1) = 2$):

```rust
fn f(x: f64) -> f64 {
    x * x
}

fn main() {
    let x = 1.0_f64;
    let derivada_exacta = 2.0;

    for i in 1..=20 {
        let h = 10.0_f64.powi(-i);
        let aproximacion = (f(x + h) - f(x)) / h;
        let error = (aproximacion - derivada_exacta).abs();
        println!("h = {:.1e} | aprox = {:.15} | error = {:.2e}", h, aproximacion, error);
    }
}
```

Al ejecutarlo verás una curva en forma de U: al reducir $h$, el error baja (disminuye el **error de truncamiento**, el término $O(h)$ que despreciaste algebraicamente)… hasta que alrededor de $h \approx 10^{-8}$ el error **rebota y crece** (explota el **error de redondeo**: $f(x+h)$ y $f(x)$ coinciden en casi todos sus dígitos). El mínimo de esa U es el compromiso óptimo entre ambas fuentes de error, y su posición la fija $\varepsilon$: por eso ocurre cerca de $\sqrt{\varepsilon_{f64}} \approx 1.5 \times 10^{-8}$.

**Lección:** "hacer $h$ infinitesimal" es una idea de $\mathbb{R}$, no de $\mathbb{F}$. En cómputo numérico hay un punto óptimo finito, y puedes medirlo en once líneas.

### Comparar flotantes: nunca con `==`

Incluso la igualdad más inocente traiciona:

```rust
fn main() {
    let x = 0.1_f64 + 0.2_f64;
    println!("0.1 + 0.2 = {:.17}", x);      // 0.30000000000000004
    println!("¿igual a 0.3? {}", x == 0.3); // false
}
```

$0.1$ no tiene expansión binaria finita (como $\frac{1}{3}$ en decimal), así que $fl(0.1) + fl(0.2) \neq fl(0.3)$. La comparación correcta traduce la definición topológica de cercanía —"$y$ está en el $\varepsilon$-entorno de $x$"— a código:

```rust
/// ¿Son a y b indistinguibles dentro de la tolerancia?
/// tol_abs: escala de tus datos (p. ej. 1e-9 para metros).
/// rel: tolerancia relativa (p. ej. 1e4 * epsilon de máquina).
fn casi_iguales(a: f64, b: f64, tol_abs: f64, rel: f64) -> bool {
    (a - b).abs() <= tol_abs.max(rel * a.abs().max(b.abs()))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn suma_binaria_no_exacta() {
        assert!(!((0.1_f64 + 0.2_f64) == 0.3));
        assert!(casi_iguales(0.1 + 0.2, 0.3, 1e-12, 1e4 * f64::EPSILON));
    }
}
```

Nota el detalle geométrico: el criterio usa $\max(\text{tol\_abs},\ \text{rel}\cdot|x|)$ porque un error absoluto fijo es absurdo cerca de cero y un error relativo puro lo es lejos de ella.

## 5. Precisión también es hardware: cuándo conviene `f32`

Elegir entre `f32` y `f64` no es solo una decisión de exactitud: es arquitectónica.

1. **Caché y ancho de banda:** un arreglo de $10^6$ elementos `f64` ocupa 8 MB; en `f32`, 4 MB. En álgebra lineal grande, el doble de datos caben en caché L1/L2 y la simulación corre limitada por tiempos de espera de memoria, no por velocidad de cálculo.
2. **SIMD (*Single Instruction, Multiple Data*):** un registro AVX2 de 256 bits procesa **ocho** `f32` por instrucción, pero solo **cuatro** `f64`. Para operaciones altamente paralelizables (producto de matrices, simulaciones de partículas), `f32` puede dar hasta el doble de rendimiento teórico.

Regla de oro:

- **`f64` por defecto** en algoritmos iterativos, sistemas lineales y simulaciones donde los errores se acumulan en el tiempo.
- **`f32`** en gráficos, inferencia de aprendizaje profundo y procesamiento de señales masivas donde el volumen de datos manda.

## 6. IA vs. Rust (por qué esto te ahorra auditorías)

Un script rápido generado por IA en Python suele asumir rangos infinitos, recorrer escalas sin avisar y comparar flotantes con `==`. Nada de eso falla ruidosamente: falla *silenciosamente*, tres páginas después, dentro de la gráfica de tu informe.

En Rust, las decisiones de este capítulo son obligatorias y visibles en el código:

1. Declaras el tipo cuando el dominio lo exige (`u8`, `i64`, `f64`): el rango pasa a ser parte del contrato.
2. Decides qué significa un fallo de rango (`checked_*`, `saturating_*`, `wrapping_*`) antes de que el modo de compilación decida por ti.
3. Comparas con tolerancias explícitas cuyo significado físico puedes defender ante un revisor.

## Micro-reto

1. Modifica el código de la sección 4 para derivar $f(x) = \sin(x)$ en $x = \pi/4$ (cuya derivada exacta es $\cos(\pi/4) \approx 0.7071$) usando `f32` y `f64`. ¿En qué $h$ se degrada cada tipo? Compáralo con $\sqrt{\varepsilon}$ de cada uno.
2. Calcula el error relativo $\frac{|\hat{y} - y|}{|y|}$ para `0.1 + 0.2` frente a `0.3` y exprésalo en múltiplos de `f64::EPSILON`.
3. Prueba `u8::MAX.wrapping_add(1)` y anota en dos líneas por qué este comportamiento sería catastrófico en un contador de eventos de un sensor.

## Resumen del capítulo

- Las matemáticas viven en $\mathbb{R}$; tu programa vive en $\mathbb{F}$ (IEEE 754). Rust pone la cota de esa traducción a mano: `f32::EPSILON`, `f64::EPSILON`.
- La asociatividad de la suma **falla** en $\mathbb{F}$: el orden de las operaciones es parte del diseño numérico.
- El desbordamiento entero es pánico en debug y *wrap* en release; tú decides con `checked_` / `saturating_` / `wrapping_` / `overflowing_`.
- La cancelación catastrófica pone un piso infranqueable al refinamiento de $h$: el error total tiene un mínimo en $h \approx \sqrt{\varepsilon}$.
- Compara flotantes con tolerancias (absoluta + relativa), jamás con `==`.
- `f32` vs `f64` es un *trade-off* entre exactitud y hardware (caché, SIMD).
