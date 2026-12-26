# Capítulo 1: Tu primera suma (y el pacto con el compilador)

Antes de hablar de memoria, punteros o álgebra lineal, hagamos que tu computadora sume dos números.

```rust
fn main() {
    let a = 7;
    let b = 5;
    let suma = a + b;
    println!("La suma es: {}", suma);
}
```

## Qué significa cada línea

* `fn main()` es el punto de arranque del programa.
* `let` guarda un valor con un nombre.
* `a + b` calcula la suma.
* `println!` imprime el resultado sustituyendo `{}`.
* `;` marca el final de la instrucción.

## Micro-reto

1. Cambia `7` y `5` por dos mediciones de tu área.
2. Intenta reasignar `a = 10;` sin `mut` y lee qué te dice el compilador: ese mensaje es tu primera aliada, no un castigo.
