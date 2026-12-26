# Apéndice B: De Python a Rust (traducciones de trabajo)

Si vienes de prototipar fórmulas o scripts rápidos en Python, Rust no busca reemplazar tu cuaderno exploratorio de un día para otro; busca darte una **segunda opinión estricta** cuando necesitas repetibilidad, tipos explícitos y manejo visible de fallos.

## Tabla rápida de equivalencias

| Tarea en Python / NumPy | Equivalente en Rust | Diferencia clave |
| :--- | :--- | :--- |
| `x = 3.14` | `let x: f64 = 3.14;` | Tamaño en memoria explícito; inmutable por defecto. |
| `for i in range(n):` | `for i in 0..n {` | Rango tipado (`usize` al indexar); sin reasignación implícita. |
| `xs = [1.0, 2.0]` | `let xs: Vec<f64> = vec![1.0, 2.0];` | Contenedor homogéneo con reglas de *ownership* y préstamos. |
| `try: ... except ValueError:` | `match texto.parse::<f64>()` / `?` | El fallo forma parte del tipo (`Result<T, E>`). |
| `None` como centinela | `Option<T>` (`Some(v)` / `None`) | No puedes usar el valor sin desempaquetarlo. |
| `assert np.allclose(a, b)` | `#[test]` + tolerancia `abs() <= eps` | Compilación y pruebas integradas con `cargo test`. |

## 1. Promedio y desviación muestral

En Python suele bastar una llamada rápida:

```python
import numpy as np

datos = [10.1, 10.3, 9.9, 10.2, 10.0]
media = float(np.mean(datos))
std = float(np.std(datos, ddof=1))
```

En Rust haces explícito el caso vacío y la referencia prestada:

```rust
fn estadisticos(datos: &[f64]) -> Option<(f64, f64)> {
    if datos.len() < 2 {
        return None;
    }
    let n = datos.len() as f64;
    let media = datos.iter().sum::<f64>() / n;
    let varianza = datos.iter().map(|x| (x - media).powi(2)).sum::<f64>() / (n - 1.0);
    Some((media, varianza.sqrt()))
}
```

## 2. Evaluación segura de una fórmula

* **En Python:** una división entre cero o un `float("nan")` avanza dentro de un arreglo y a veces solo se nota al inspeccionar el gráfico final.
* **En Rust:** puedes condicionar el cálculo a finitud y dominio antes de devolver `Ok(...)` o `Err(...)`, evitando propagar basura numérica.

## 3. Contraste IA vs. Rust al migrar scripts

Cuando pides a una IA que "traduzca este script de Python a Rust", es frecuente que rellene huecos con `.unwrap()`, `as f64` indiscriminados o estructuras clónicas. Al auditar la traducción:

1. Confirma que `ddof` / convenciones estadísticas coincidan con tu referencia.
2. Revisa que los errores de E/S o parseo conserven contexto (línea, columna, valor).
3. Conserva un caso de prueba de referencia en Python/Julia/SageMath para contrastar resultados.