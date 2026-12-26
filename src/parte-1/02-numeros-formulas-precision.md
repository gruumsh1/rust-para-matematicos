# Capítulo 2: Números, fórmulas y trampas de precisión

En el capítulo anterior sumaste dos enteros pequeños y todo salió limpio. En matemáticas e ingeniería, el problema empieza cuando el código **sí compila y sí imprime un número**, pero ese número es falso.

## 1. Desbordamiento entero (*overflow*): cuando el reloj da la vuelta

Los tipos enteros tienen un rango finito. Por ejemplo, un entero sin signo de 8 bits (`u8`) solo representa valores de $0$ a $255$. Si intentas guardar $255 + 1$:

```rust
fn main() {
    let a: u8 = 250;
    let b: u8 = 10;

    // En modo debug suele entrar en pánico; en release puede envolver (wrap)
    let suma_segura = a.checked_add(b);
    let suma_saturada = a.saturating_add(b);

    println!("checked_add: {:?}", suma_segura);
    println!("saturating_add: {}", suma_saturada);
}
```

* **`checked_add`** devuelve `None` si hay desbordamiento: te obliga a notar que el cálculo perdió validez.
* **`saturating_add`** se queda en el límite (`255`) en lugar de fingir que $250 + 10 = 4$.

## 2. Flotantes (`f64`): no todo decimal exacto es binario exacto

En cómputo científico se usa `f64` por defecto, pero la representación binaria no expresa exactamente todos los decimales base 10:

```rust
fn main() {
    let x = 0.1_f64 + 0.2_f64;
    let esperado = 0.3_f64;

    println!("0.1 + 0.2 = {:.17}", x);
    println!("diferencia = {:.3e}", (x - esperado).abs());
}
```

Para comparar resultados numéricos, **nunca** confíes en `==` sin tolerancia: usa una cota $|x - \text{esperado}| \le \varepsilon$.

## 3. IA vs. Rust (primer chequeo)

Si le pides a una IA un script rápido en Python para sumar acumulados o escalar unidades, es común que omita cotas de tipo, asuma rangos infinitos o mezcle escalas sin avisar. En Rust:

1. Declara explícitamente el tipo cuando el dominio lo exige (`u8`, `u32`, `f64`).
2. Decide qué significa un fallo de rango (`checked_*`, `saturating_*` o rechazo explícito).
3. Valida fórmulas con invariantes y tolerancias antes de dar por bueno el resultado.

## Micro-reto

1. Calcula el error relativo $\frac{|\hat{y} - y|}{|y|}$ para `0.1 + 0.2` frente a `0.3`.
2. Prueba qué pasa con `u8::MAX` usando `wrapping_add(1)` y anota por qué es peligroso en contadores o índices.