# Capítulo 6: Listas, vectores y mediciones

En ingeniería y ciencia casi nunca trabajas con un solo escalar: tienes series de tiempo, réplicas de un experimento, lecturas de sensores o residuos de un ajuste. En Rust, la colección contigua más usada para esto es `Vec<T>` (un vector dinámico en el *heap*).

## 1. Crear y poblar un `Vec<T>`

```rust
fn main() {
    let mut lecturas: Vec<f64> = Vec::new();
    lecturas.push(101.2);
    lecturas.push(101.5);
    lecturas.push(100.9);

    let otras = vec![101.1, 101.4];
    lecturas.extend(otras);

    println!("Total de muestras: {}", lecturas.len());
}
```

## 2. Acceso seguro vs. acceso por índice

Indexar con `lecturas[i]` entra en pánico si `i` se sale del rango. Para datos externos o lotes de tamaño variable, `.get(i)` devuelve `Option<&T>`:

```rust
fn main() {
    let datos = vec![12.0_f64, 15.5, 14.2];

    match datos.get(5) {
        Some(valor) => println!("Muestra 5: {valor}"),
        None => println!("Índice 5 fuera de rango (len = {})", datos.len()),
    }
}
```

## 3. Estadísticos básicos sin copiar de más

Con iteradores puedes calcular media, varianza muestral y extremos recorriendo el vector una sola vez por métrica:

```rust
fn resumen_muestral(xs: &[f64]) -> Option<(f64, f64, f64, f64)> {
    if xs.is_empty() {
        return None;
    }

    let n = xs.len() as f64;
    let suma: f64 = xs.iter().sum();
    let media = suma / n;

    let min = xs.iter().copied().fold(f64::INFINITY, f64::min);
    let max = xs.iter().copied().fold(f64::NEG_INFINITY, f64::max);

    let var_muestral = if xs.len() > 1 {
        let ss: f64 = xs.iter().map(|x| (x - media).powi(2)).sum();
        ss / (n - 1.0)
    } else {
        0.0
    };

    Some((media, var_muestral, min, max))
}

fn main() {
    let lecturas = [10.1, 10.3, 9.9, 10.2, 10.0];
    if let Some((media, s2, min, max)) = resumen_muestral(&lecturas) {
        println!("media={media:.3}, s^2={s2:.5}, min={min}, max={max}");
    }
}
```

### Detalles clave
* **`&[f64]` (rebanada / *slice*)**: permite pasar tanto un `Vec<f64>` como un arreglo fijo `[f64; N]` sin duplicar memoria.
* **Vector vacío controlado**: `resumen_muestral` devuelve `None` en lugar de dividir entre cero (`n = 0`) o entre `n - 1 = 0` sin avisar.

## 4. IA vs. Rust (listas vacías y *NaN* en reducciones)

En Python es común escribir `np.mean([])` (que produce `nan` con advertencia) o `min(lista)` (que lanza `ValueError` si está vacía). En Rust:

1. Exiges explícitamente qué ocurre con colecciones vacías (`Option`).
2. Separar lectura prestada (`&[f64]`) de mutación (`&mut Vec<f64>`) evita que una función modifique tu serie de mediciones por accidente.
3. Puedes acotar filtros antes de resumir (por ejemplo, descartar lecturas `is_finite()`).

## Micro-reto

1. Filtra un `Vec<f64>` para conservar solo valores finitos (`x.is_finite()`) antes de llamar a `resumen_muestral`.
2. Escribe una prueba unitaria con `#[test]` que compruebe que `resumen_muestral(&[])` devuelve `None`.