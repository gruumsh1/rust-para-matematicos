# Capítulo 4: Decisiones, casos y repeticiones

En matemáticas e ingeniería casi ningún cálculo se reduce a una sola línea: hay regímenes de operación, condiciones de frontera y procesos iterativos (como evaluar una serie o buscar un punto fijo). En este capítulo verás cómo controlar el flujo en Rust sin perder claridad.

## 1. Condicionales: `if` y `else` (y el `if` como expresión)

En Rust, `if` no solo bifurca: **devuelve un valor** cuando todas sus ramas producen el mismo tipo.

```rust
fn main() {
    let reynolds = 1450.0_f64;

    let regimen = if reynolds < 2000.0 {
        "Laminar"
    } else if reynolds <= 4000.0 {
        "Transición"
    } else {
        "Turbulento"
    };

    println!("Re = {} -> régimen {}", reynolds, regimen);
}
```

## 2. Coincidencia de patrones con `match`

Cuando tienes varios estados o categorías discretas, `match` es más legible que una cadena larga de `if/else` y te obliga a contemplar todos los casos:

```rust
enum CriterioParada {
    Iteraciones(u32),
    Tolerancia(f64),
}

fn main() {
    let criterio = CriterioParada::Tolerancia(1e-6);

    match criterio {
        CriterioParada::Iteraciones(n) => println!("Máximo {} iteraciones", n),
        CriterioParada::Tolerancia(eps) => println!("Detener cuando |err| <= {:.1e}", eps),
    }
}
```

## 3. Bucles: `loop`, `while` y `for`

### `loop` (repetición controlada o con retorno)
Útil para reintentos, validaciones o iteraciones con condición de salida interna:

```rust
fn main() {
    let mut k: u32 = 0;
    let resultado = loop {
        k += 1;
        if k * k >= 50 {
            break k;
        }
    };
    println!("Primer entero con k^2 >= 50: {}", resultado);
}
```

### `while` (mientras se cumpla una condición)
Ideal para esquemas iterativos condicionados a un estado:

```rust
fn main() {
    let mut x = 1.0_f64;
    let mut pasos = 0;

    while x > 0.05 {
        x *= 0.5;
        pasos += 1;
    }

    println!("Tras {} mitades, x = {}", pasos, x);
}
```

### `for` (rangos y colecciones sin índices rotos)
Para recorrer rangos finitos, `for` evita errores de *off-by-one* típicos de los índices manuales:

```rust
fn main() {
    let mut suma_parcial = 0.0_f64;

    for n in 1..=10 {
        suma_parcial += 1.0 / (n as f64).powi(2);
    }

    println!("Suma parcial de 1/n^2 (n=1..=10): {:.6}", suma_parcial);
}
```

## 4. IA vs. Rust (bucles infinitos y cotas de seguridad)

Un script generado por IA para un método iterativo (Newton, bisección, gradiente) a veces omite el contador máximo de iteraciones o confía en una condición flotante que nunca se cumple (`while error > tol`).

En Rust:
1. Exige **cotas explícitas** (`max_iter`) junto con la tolerancia.
2. Usa `break valor` en `loop` cuando quieras devolver un estado final explícito.
3. Prefiere `for` con rangos (`1..=N`) para recorridos acotados.

## Micro-reto

1. Calcula la suma parcial de la serie alternante $\sum_{n=1}^{N} \frac{(-1)^{n+1}}{n}$ con `for` para $N = 100$ y compárala con $\ln(2)$.
2. Agrega un contador de seguridad a un `while` para que imprima una advertencia si no converge en `1000` pasos.