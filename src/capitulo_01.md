# Capítulo 1: Fundamentos Numéricos en Rust — Precisión, Memoria y Error

Para quienes nos movemos en el ámbito de las matemáticas y la ingeniería, existe una brecha fundamental entre la teoría pura y la implementación computacional. En el papel trabajamos con el conjunto de los números reales $\mathbb{R}$, un espacio continuo e infinito. En la computadora trabajamos con subconjuntos finitos y discretos.

Rust, como lenguaje de sistemas, no oculta esta realidad. Al contrario: expone las características del hardware de forma explícita, lo que permite a la persona desarrolladora tomar decisiones informadas sobre precisión, rendimiento y estabilidad numérica.

En este capítulo exploraremos cómo Rust representa los números, cómo maneja los límites de la aritmética computacional y cómo evitar las trampas clásicas del error numérico.

## 1.1 La brecha entre $\mathbb{R}$ y la Aritmética de Máquina

En matemáticas puras la suma es asociativa: $(a + b) + c = a + (b + c)$. En la aritmética de punto flotante de una computadora, esta propiedad **no se cumple**.

Las computadoras modernas utilizan el estándar **IEEE 754** para representar números reales. Este estándar define un conjunto finito de números de punto flotante $\mathbb{F}$, caracterizado por:

- Una base $\beta$ (generalmente 2 en hardware moderno).
- Una precisión $p$ (número de dígitos en la mantisa).
- Un rango de exponentes $[e_{min}, e_{max}]$.

Cualquier número real $x$ que no pertenezca a $\mathbb{F}$ debe ser aproximado por un número de máquina $fl(x)$. El error de redondeo unitario, o **épsilon de máquina** ($\epsilon$), es la cota superior del error relativo al redondear.

En Rust podemos calcular el épsilon de máquina para diferentes precisiones:

```rust
fn main() {
    // Épsilon de máquina para f32 (precisión simple)
    let epsilon_f32 = f32::EPSILON;
    // Épsilon de máquina para f64 (precisión doble)
    let epsilon_f64 = f64::EPSILON;

    println!("Épsilon para f32: {:.10e}", epsilon_f32);
    println!("Épsilon para f64: {:.10e}", epsilon_f64);

    // Demostración de la no asociatividad
    let a: f64 = 1e16;
    let b: f64 = 1.0;
    let c: f64 = -1e16;

    let res1 = (a + b) + c;
    let res2 = a + (b + c);

    println!("(a + b) + c = {}", res1); // Resultado: 0.0
    println!("a + (b + c) = {}", res2); // Resultado: 1.0
}
```

**Análisis ingenieril:** cuando se diseñan algoritmos para simulaciones a largo plazo (como la integración de ecuaciones diferenciales), el orden de las operaciones no es un detalle de estilo; es una cuestión de estabilidad. Sumar primero los números de menor magnitud minimiza la pérdida de dígitos significativos.

## 1.2 Aritmética de Enteros y el Desbordamiento (Overflow)

A diferencia de C o C++, donde el desbordamiento de enteros resulta en comportamiento indefinido o en una envoltura silenciosa, Rust adopta un enfoque defensivo.

Rust distingue entre dos modos de compilación:

1. **Modo Debug (`cargo build`):** las operaciones que desbordan el tipo causan un *pánico* (la ejecución se detiene). Esto es invaluable durante el desarrollo y las pruebas.
2. **Modo Release (`cargo build --release`):** las operaciones desbordadas realizan una envoltura en complemento a dos para maximizar el rendimiento.

### Tipos de datos enteros en Rust

| Tipo | Tamaño | Rango |
|---|---|---|
| `i8` | 8 bits | $-128$ a $127$ |
| `i16` | 16 bits | $-32{,}768$ a $32{,}767$ |
| `i32` | 32 bits | $-2^{31}$ a $2^{31}-1$ |
| `i64` | 64 bits | $-2^{63}$ a $2^{63}-1$ |
| `i128` | 128 bits | $-2^{127}$ a $2^{127}-1$ |
| `u8` a `u128` | 8 a 128 bits | $0$ a $2^n - 1$ (sin signo) |

### Aritmética segura y explícita

Para aplicaciones críticas (criptografía, procesamiento de señales o sistemas embebidos), Rust proporciona métodos intrínsecos para manejar el desbordamiento de forma explícita, evitando tanto los pánicos inesperados como los errores silenciosos:

```rust
fn main() {
    let max_i32 = i32::MAX;

    // 1. checked_add: retorna Option<i32>. None si hay overflow.
    let resultado_seguro = max_i32.checked_add(1);
    println!("checked_add(1)      => {:?}", resultado_seguro);   // None

    // 2. wrapping_add: envoltura en complemento a dos (comportamiento de C).
    let resultado_envuelto = max_i32.wrapping_add(1);
    println!("wrapping_add(1)     => {}", resultado_envuelto);    // -2147483648 (i32::MIN)

    // 3. saturating_add: se detiene en el valor máximo (útil en audio/imagen).
    let resultado_saturado = max_i32.saturating_add(1);
    println!("saturating_add(1)   => {}", resultado_saturado);    // 2147483647 (i32::MAX)

    // 4. overflowing_add: retorna una tupla (resultado, bool_de_overflow).
    let (resultado, hubo_overflow) = max_i32.overflowing_add(1);
    println!("overflowing_add(1)  => ({}, {})", resultado, hubo_overflow); // (-2147483648, true)
}
```

**Aplicación práctica:** en el procesamiento de imágenes o señales digitales, donde los píxeles o muestras suelen representarse como `u8` (0 a 255), usar `saturating_add` es la práctica estándar. Si se suma ruido a un píxel blanco (255), el resultado debe permanecer en 255, no envolver a 0 (lo que crearía un píxel negro).

## 1.3 Punto Flotante: `f32` vs `f64`

Rust ofrece dos tipos de punto flotante nativos:

- **`f32`**: precisión simple (32 bits). 1 bit de signo, 8 bits de exponente, 23 bits de mantisa.
- **`f64`**: precisión doble (64 bits). 1 bit de signo, 11 bits de exponente, 52 bits de mantisa.

### La catástrofe de la cancelación

Uno de los errores más graves en el análisis numérico es la **cancelación catastrófica**. Ocurre cuando se restan dos números de punto flotante muy cercanos entre sí: los dígitos más significativos se cancelan y el resultado queda dominado por los errores de redondeo de los operandos originales.

Consideremos la aproximación numérica de la derivada de $f(x) = x^2$ en $x = 1$ usando diferencias finitas:

$$
f'(x) \approx \frac{f(x+h) - f(x)}{h}
$$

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

        println!("h = {:.1e} | Aprox: {:.15} | Error: {:.2e}", h, aproximacion, error);
    }
}
```

**Observación:** al ejecutar este código se notará que el error disminuye inicialmente a medida que $h$ se hace más pequeño (reduciendo el error de truncamiento). Sin embargo, a partir de cierto punto (alrededor de $h = 10^{-8}$ para `f64`), el error **comienza a aumentar drásticamente**. Esto se debe a que $f(x+h)$ y $f(x)$ son tan cercanos que, al restarlos, se pierden todos los dígitos significativos.

**Lección para la persona ingeniera:** en algoritmos numéricos, "hacer $h$ infinitamente pequeño" no siempre mejora la precisión. Existe un punto óptimo donde el error de truncamiento y el error de redondeo se equilibran.

## 1.4 Rendimiento, Memoria y Hardware

La elección entre `f32` y `f64` no es solo una decisión de precisión; es una decisión arquitectónica.

1. **Ancho de banda de memoria y caché:** un arreglo de $1{,}000{,}000$ elementos `f64` ocupa 8 MB, mientras que el mismo arreglo en `f32` ocupa 4 MB. En problemas de álgebra lineal a gran escala, usar `f32` permite que el doble de datos quepan en la memoria caché L1/L2 del procesador, reduciendo drásticamente los tiempos de espera (latencia de memoria).
2. **SIMD (Single Instruction, Multiple Data):** las CPU modernas poseen instrucciones vectoriales (como AVX2 o AVX-512 en x86, o NEON en ARM). Un registro AVX2 de 256 bits puede procesar **ocho** operaciones `f32` simultáneamente, pero solo **cuatro** operaciones `f64`. Para algoritmos altamente paralelizables (como la multiplicación de matrices o simulaciones de partículas), `f32` puede ofrecer hasta el doble de rendimiento teórico.

### Regla de oro en la ingeniería de cómputo

- **Usar `f64` por defecto** en algoritmos iterativos, resolución de sistemas lineales y cualquier simulación donde los errores se acumulen con el tiempo.
- **Usar `f32`** en gráficos por computadora (donde la precisión visual es suficiente), aprendizaje profundo (inferencia) y procesamiento de señales donde el volumen de datos es masivo y el hardware está optimizado para precisión simple.

## Resumen del capítulo

- Las matemáticas puras operan en $\mathbb{R}$; las computadoras operan en $\mathbb{F}$ (IEEE 754).
- Rust previene errores silenciosos en enteros mediante pánicos en modo *debug* y ofrece métodos explícitos (`checked_`, `wrapping_`, `saturating_`) para entornos de producción.
- La no asociatividad de la suma y la cancelación catastrófica son riesgos reales que la persona desarrolladora debe mitigar reordenando operaciones y analizando el error.
- La elección de precisión (`f32` vs `f64`) es un compromiso (*trade-off*) entre exactitud numérica y rendimiento de hardware (caché, SIMD).

---

> **Ejercicio propuesto:** modifica el código de la sección 1.3 para calcular la derivada de $f(x) = \sin(x)$ en $x = \pi/4$. Experimenta con `f32` y `f64`. ¿En qué valor de $h$ comienza a degradarse la precisión en cada tipo de dato? ¿Coincide con el épsilon de máquina de cada tipo?
