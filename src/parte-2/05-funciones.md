# Capítulo 5: Funciones

Hasta ahora pusiste todo el cálculo dentro de `main()`. En cuanto un problema crece —por ejemplo, evaluar una función, calcular un promedio y luego graficar o validar un residuo—, meterlo todo en un solo bloque vuelve el código difícil de auditar. Las funciones te permiten **nombrar una operación matemática**, aislar sus entradas y probarla por separado.

## 1. Anatomía de una función en Rust

En Rust, los tipos de los parámetros y del retorno son **obligatorios** en la firma de la función. Eso funciona como un contrato matemático:

```rust
fn norma_euclidiana(x: f64, y: f64) -> f64 {
    (x.powi(2) + y.powi(2)).sqrt()
}

fn main() {
    let r = norma_euclidiana(3.0, 4.0);
    println!("||v||_2 = {}", r);
}
```

### Detalles clave
* **`x: f64, y: f64`**: el compilador impide llamar a la función con textos o enteros sin conversión explícita.
* **`-> f64`**: declara el tipo de salida.
* **Sin punto y coma al final**: la última expresión `(x.powi(2) + y.powi(2)).sqrt()` es el valor de retorno. Usar `;` la convertiría en sentencia y devolvería `()` (vacío).

## 2. Retorno temprano y guardas (`return`)

Cuando hay condiciones de dominio o casos borde, `return` permite salir antes sin anidar todo en un `if/else` profundo:

```rust
fn raiz_cuadrada_segura(x: f64) -> Option<f64> {
    if x < 0.0 || x.is_nan() {
        return None;
    }
    Some(x.sqrt())
}

fn main() {
    for valor in [9.0, 0.0, -4.0] {
        match raiz_cuadrada_segura(valor) {
            Some(r) => println!("sqrt({valor}) = {r}"),
            None => println!("sqrt({valor}) fuera del dominio real"),
        }
    }
}
```

## 3. Pruebas unitarias pegadas a la fórmula (`#[cfg(test)]`)

Una de las mayores ventajas para ingeniería es poder verificar una función con casos conocidos (y casos límite) sin depender de teclear a mano en la consola:

```rust
fn celsius_a_kelvin(c: f64) -> Option<f64> {
    let k = c + 273.15;
    if k < 0.0 {
        None
    } else {
        Some(k)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn cero_absoluto_y_ebullicion() {
        assert_eq!(celsius_a_kelvin(0.0), Some(273.15));
        assert_eq!(celsius_a_kelvin(-300.0), None);
    }
}
```

Puedes ejecutar estas pruebas con:

```bash
cargo test
```

## 4. IA vs. Rust (auditar funciones antes de confiar)

Cuando una IA escribe una función en Python, suele asumir que el dominio es válido y rara vez incluye pruebas de frontera. En Rust:

1. La firma **documenta y exige** los tipos en cada llamada.
2. `Option` o `Result` hacen visible si una función puede fallar por dominio (`x < 0`, división entre cero).
3. `cargo test` convierte tu criterio matemático en una red de seguridad repetible.

## Micro-reto

1. Escribe `area_trapecio(base_mayor: f64, base_menor: f64, altura: f64) -> Option<f64>` que devuelva `None` si alguna longitud es negativa o no finita.
2. Añade un `#[test]` que verifique un trapecio de bases `10.0` y `6.0` con altura `4.0` (área `32.0`).