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

## La conexión matemática: una variable es una asignación

En matemáticas escribes $s = a + b$ con $a := 7$, $b := 5$ y la igualdad es *definición*: $s$ queda determinado por $a$ y $b$. Rust traduce esa idea casi literalmente:

* `let suma = a + b;` **define** `suma` igual que $s := a + b$. Una vez fijado, no cambia: en Rust, como en una demostración, una variable definida conserva su valor (inmutabilidad).
* Si necesitas una sucesión que sí evoluciona ($x_{k+1} = g(x_k)$), debes declararlo: `let mut x = ...`. El `mut` dice "aquí hay estado que cambia", exactamente como el índice $k$ en una iteración.

Por eso `a = 10;` después de `let a = 7;` es error: equivaldría a escribir $7 = 10$ en medio de una prueba. El compilador no te regaña; te recuerda que tu notación dejó de ser consistente.

## Micro-reto

1. Cambia `7` y `5` por dos mediciones de tu área.
2. Intenta reasignar `a = 10;` sin `mut` y lee qué te dice el compilador: ese mensaje es tu primera aliada, no un castigo.
3. Convierte el programa en una secuencia geométrica: con `let mut termino = 1.0_f64`, itera mentalmente (sin bucles todavía) multiplicando por $2$ cinco veces y guarda cada valor en variables distintas (`t1..=t5`). Compáralo con $t_k = 2^k$.
