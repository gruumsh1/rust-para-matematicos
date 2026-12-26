# Capítulo 7: El diccionario de errores del compilador

En muchos lenguajes, el primer aviso de un problema ocurre cuando el programa ya está corriendo en producción o a mitad de una simulación. En Rust, el compilador (`rustc`) actúa como un revisor estricto antes de ejecutar una sola línea: sus mensajes suelen ser largos, pero casi siempre incluyen **dónde** falló, **por qué** y **una sugerencia concreta**.

## 1. Cómo leer un error de `rustc` sin frustrarte

Cuando veas un bloque rojo en la terminal, léelo en este orden:

1. **El código y resumen (`error[E0xxx]`):** qué regla se rompió.
2. **La flecha de ubicación (`-->`):** el archivo y la línea exacta.
3. **Las notas y ayudas (`note:` / `help:`):** qué espera el tipo o cómo repararlo.

## 2. Los 4 errores clásicos al empezar en cálculo/ingeniería

### `E0308`: tipos incompatibles (mezcla de escalares o unidades)
Ocurre cuando intentas asignar o sumar un tipo donde se espera otro (por ejemplo, `f64` y `i32` sin conversión explícita):

```rust
fn main() {
    let pasos: i32 = 10;
    let delta: f64 = 0.5;
    // Error E0308 si escribes: let total = pasos + delta;
    let total = (pasos as f64) + delta;
    println!("total = {total}");
}
```

### `E0384`: intentar reasignar una variable inmutable
En Rust las variables son inmutables por defecto para evitar mutaciones accidentales. Si necesitas acumular un estado, declara `mut`:

```rust
fn main() {
    let mut acumulado = 0.0_f64;
    acumulado += 1.25;
    println!("acumulado = {acumulado}");
}
```

### `E0382`: uso de valor movido (*borrow checker* en acción)
Aparece cuando un tipo dueño de memoria en el *heap* (como `Vec<f64>` o `String`) se transfiere a una función y luego intentas leerlo como si siguiera intacto:

```rust
fn promedio(datos: &[f64]) -> f64 {
    datos.iter().sum::<f64>() / (datos.len() as f64)
}

fn main() {
    let muestras = vec![2.0, 4.0, 6.0];
    let m = promedio(&muestras); // prestamos (&), no movemos
    println!("m = {m}, n = {}", muestras.len());
}
```

### `E0599` / `E0277`: método o rasgo (*trait*) faltante
Suele pasar al llamar a un método sobre un `Option` o `Result` sin desempaquetar, o al intentar ordenar flotantes con `.sort()` (que exige `Ord`, mientras que `f64` tiene `NaN` y usa `total_cmp`):

```rust
fn main() {
    let mut v = vec![3.0_f64, f64::NAN, 1.0];
    v.sort_by(|a, b| a.total_cmp(b));
    println!("{v:?}");
}
```

## 3. Comandos útiles para diagnosticar

* **`cargo check`**: valida tipos y préstamos sin gastar tiempo generando el binario final.
* **`rustc --explain E0382`**: muestra la explicación detallada y ejemplos oficiales de un código de error.
* **`cargo clippy`**: señala patrones frágiles o redundantes antes de dar por cerrado un módulo.

## 4. IA vs. Rust (cuando el código "compila a medias")

Si una IA te entrega un fragmento con errores de compilación, no le pidas a ciegas *"arréglalo"* diez veces seguidas: pega el `error[E0xxx]` exacto y exige que conserve el contrato de tipos. Aprender a leer `rustc` te ahorra depurar resultados silenciosamente falsos después.

## Micro-reto

1. Provoca a propósito un `E0308` sumando `usize` y `f64`, y corrígelo con conversión explícita.
2. Ejecuta `rustc --explain E0308` en tu terminal y resume en dos líneas qué distingue a una coerción de una conversión.