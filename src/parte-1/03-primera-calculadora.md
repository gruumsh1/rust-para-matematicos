# Capítulo 3: Tu primera calculadora

Hasta ahora tus programas siempre sumaban los mismos números escritos en el código. En este capítulo vas a construir una calculadora de consola que **lee datos del usuario**, valida lo que entra y realiza las cuatro operaciones básicas sin mentir cuando algo sale mal (como dividir entre cero).

## 1. Leer una línea desde el teclado

Para recibir texto en la terminal usamos la biblioteca estándar (`std::io`):

```rust
use std::io;

fn leer_numero(mensaje: &str) -> f64 {
    loop {
        println!("{}", mensaje);

        let mut entrada = String::new();
        io::stdin()
            .read_line(&mut entrada)
            .expect("No se pudo leer la entrada");

        match entrada.trim().parse::<f64>() {
            Ok(numero) => return numero,
            Err(_) => println!("Entrada inválida. Escribe un número real (ej. 3.14)."),
        }
    }
}
```

### Qué ocurre aquí
* `String::new()` crea una caja vacía para guardar lo que teclees.
* `.trim()` quita el salto de línea final (`\n`).
* `.parse::<f64>()` intenta convertir el texto en número decimal.
* `match` te obliga a atender ambos casos: éxito (`Ok`) o error (`Err`).

## 2. La calculadora completa

Reemplaza tu `src/main.rs` con:

```rust
use std::io;

fn leer_numero(mensaje: &str) -> f64 {
    loop {
        println!("{}", mensaje);

        let mut entrada = String::new();
        io::stdin()
            .read_line(&mut entrada)
            .expect("No se pudo leer la entrada");

        match entrada.trim().parse::<f64>() {
            Ok(numero) => return numero,
            Err(_) => println!("Entrada inválida. Intenta de nuevo."),
        }
    }
}

fn main() {
    let a = leer_numero("Ingresa el primer número (a):");
    let b = leer_numero("Ingresa el segundo número (b):");

    println!("Ingresa la operación (+, -, *, /):");
    let mut op = String::new();
    io::stdin()
        .read_line(&mut op)
        .expect("No se pudo leer la operación");

    match op.trim() {
        "+" => println!("{} + {} = {}", a, b, a + b),
        "-" => println!("{} - {} = {}", a, b, a - b),
        "*" => println!("{} * {} = {}", a, b, a * b),
        "/" => {
            if b == 0.0 {
                println!("Error: no se puede dividir entre cero.");
            } else {
                println!("{} / {} = {}", a, b, a / b);
            }
        }
        otra => println!("Operación no reconocida: '{}'", otra),
    }
}
```

Pruébala con:

```bash
cargo run
```

## 3. IA vs. Rust (el hábito de validar entradas)

Un script rápido generado por IA suele hacer `float(input())` y continuar. Si alguien escribe `"abc"` o ingresa `0` en un denominador, el programa se cae a mitad de la corrida o propaga `inf` / `NaN` silenciosamente hacia el siguiente cálculo.

En Rust:
1. **`parse()` devuelve `Result`**: no puedes usar el número sin decidir qué hacer si el texto no es válido.
2. **`match` exige cobertura completa**: no puedes olvidar el caso de una operación desconocida gracias a la rama `otra => ...`.

## Micro-reto

1. Agrega la operación potencia (`^`) usando `a.powf(b)`.
2. Agrega una validación extra para la división: en lugar de `b == 0.0`, prueba qué pasa si consideras cero a cualquier número con $|b| < 10^{-12}$.