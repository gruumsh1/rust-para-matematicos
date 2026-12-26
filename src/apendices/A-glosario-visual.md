# Apéndice A: Glosario visual de Rust para cálculo e ingeniería

Este glosario reúne los términos que aparecen en el libro con una **idea mental rápida**, un **ejemplo mínimo** y el **riesgo que ayuda a evitar** en código científico o asistido por IA.

## Mapa rápido de conceptos

| Término | Idea mental | Riesgo que previene |
| :--- | :--- | :--- |
| **Binding (`let` / `let mut`)** | Etiqueta sobre un valor; por defecto es de solo lectura. | Mutaciones accidentales dentro de bucles o fórmulas. |
| **Tipo primitivo (`f64`, `u8`, `usize`)** | Tamaño exacto en memoria y regla de aritmética. | Desbordamientos o pérdidas de precisión sin aviso. |
| **Slice (`&[T]`)** | Ventana de lectura sobre un arreglo o `Vec<T>` sin copiar. | Clonar lotes grandes de datos solo para resumirlos. |
| **Ownership y borrow (`&`, `&mut`)** | Un dueño principal; préstamos controlados de lectura o escritura. | Lecturas inválidas, liberaciones dobles o carreras de datos. |
| **`Option<T>`** | Caja que puede tener `Some(v)` o estar vacía (`None`). | Confundir ausencia de dato con `0`, `-1` o `NaN`. |
| **`Result<T, E>`** | Caja que entrega `Ok(v)` o explica el fallo `Err(e)`. | Ignorar errores de archivo, parseo o dominio en silencio. |
| **Newtype** | Envoltura de un campo (`struct Metros(f64)`). | Sumar magnitudes incompatibles o confundir unidades. |
| **Macro (`println!`, `vec!`)** | Generador de código en compilación (se nota por `!`). | Formatos inseguros o construcción repetitiva propensa a errar. |

## 1. Memoria y préstamos

* **Stack vs. Heap:** el *stack* guarda valores de tamaño fijo con acceso inmediato (como `f64` o `struct Metros(f64)`); el *heap* aloja estructuras dinámicas (como `Vec<f64>` o `String`).
* **Préstamo compartido (`&T`):** varios lectores pueden inspeccionar una serie de mediciones al mismo tiempo, pero nadie puede mutarla mientras dure el préstamo.
* **Préstamo exclusivo (`&mut T`):** un solo escritor puede modificar la estructura en ese tramo, evitando escrituras intercaladas.

```rust
fn max_absoluto(muestras: &[f64]) -> Option<f64> {
    muestras
        .iter()
        .copied()
        .filter(|x| x.is_finite())
        .map(f64::abs)
        .reduce(f64::max)
}
```

## 2. Valores faltantes y errores

* **`Option<T>`:** ideal para dominios acotados o búsquedas (`sqrt` en reales no negativos, `.get(i)` en un vector).
* **`Result<T, E>`:** ideal para fronteras externas (lectura de CSV, conversión de texto, validación con contexto de línea).
* **Operador `?`:** propaga `Err` (o `None`) hacia arriba sin anidar `match` en cada paso.

```rust
fn parsear_factor(texto: &str) -> Result<f64, String> {
    let valor = texto.trim().parse::<f64>().map_err(|e| e.to_string())?;
    if !valor.is_finite() {
        return Err("El factor no es finito".to_string());
    }
    Ok(valor)
}
```

## 3. Modelado matemático

* **`enum` algebraico:** agrupa estados mutuamente excluyentes y puede cargar datos distintos en cada variante (por ejemplo, `Convergio { iteraciones, residuo }` frente a `Divergio`).
* **Trait (`Debug`, `Copy`, `PartialEq`):** contrato de capacidades que el compilador verifica; `#[derive(...)]` genera implementaciones estándar cuando los campos lo permiten.

## 4. Contraste con código generado por IA

Un glosario sirve también como **criterio de auditoría**: si un fragmento sugerido por IA usa `unwrap()` en datos externos, mezcla unidades sin *newtypes* o convierte fallos en ceros silenciosos, marca el bloque para revisión antes de integrarlo a un cálculo.