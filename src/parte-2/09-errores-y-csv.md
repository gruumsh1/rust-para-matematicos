# Capítulo 9: Manejo real de errores y lectura de CSV

En los capítulos anteriores usaste `expect()` en entradas de consola para no complicar el inicio. En un proyecto real de análisis de datos o ingeniería, **el archivo puede no existir, una fila puede venir corrupta o un sensor puede reportar `"N/A"`**. En este capítulo vas a propagar errores de forma explícita con `Result<T, E>` y el operador `?`, leyendo un CSV línea por línea sin esconder fallos.

## 1. De `unwrap()`/`expect()` a `Result` y el operador `?`

Cuando una función puede fallar por razones externas (disco, formato, red), no debe decidir sola que el programa muera: debe **devolver `Result<T, E>`** para que quien la llama decida qué hacer.

El operador `?` es un atajo limpio: si el resultado es `Ok(valor)`, lo extrae; si es `Err(e)`, **sale de la función de inmediato** devolviendo ese error.

```rust
use std::fs::File;
use std::io::{self, BufRead, BufReader};

fn leer_lineas(ruta: &str) -> Result<Vec<String>, io::Error> {
    let archivo = File::open(ruta)?;
    let lector = BufReader::new(archivo);

    let mut lineas = Vec::new();
    for linea in lector.lines() {
        lineas.push(linea?);
    }

    Ok(lineas)
}
```

## 2. Un tipo de error propio para tu dominio

En un CSV científico no solo fallan los archivos (`io::Error`): también falla el **parseo numérico** o el **número de columnas**. Un `enum` de error te permite distinguir qué pasó y en qué línea:

```rust
use std::fmt;

#[derive(Debug)]
enum ErrorCsv {
    Io { linea: Option<usize>, detalle: String },
    Formato { linea: usize, contenido: String },
    NumeroInvalido { linea: usize, campo: String, valor: String },
}

impl fmt::Display for ErrorCsv {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ErrorCsv::Io { linea, detalle } => match linea {
                Some(n) => write!(f, "Error de E/S en línea {n}: {detalle}"),
                None => write!(f, "Error de E/S: {detalle}"),
            },
            ErrorCsv::Formato { linea, contenido } => {
                write!(f, "Línea {linea} mal formada: '{contenido}'")
            }
            ErrorCsv::NumeroInvalido { linea, campo, valor } => {
                write!(f, "Línea {linea}, campo '{campo}' inválido: '{valor}'")
            }
        }
    }
}
```

## 3. Lector de CSV mínimo y auditable (sin magia oculta)

Supón que tienes `mediciones.csv`:

```text
tiempo,temperatura
0.0,21.5
1.0,22.1
2.0,N/A
3.0,22.8
```

En lugar de convertir `"N/A"` silenciosamente en `0.0` o ignorar la fila sin avisar, nuestro lector separa **datos válidos** y **errores con número de línea**. (Este bloque es el programa completo: incluye el `enum ErrorCsv` de la sección 2 para que puedas copiarlo y ejecutarlo tal cual.)

```rust
use std::fmt;

#[derive(Debug)]
enum ErrorCsv {
    Formato { linea: usize, contenido: String },
    NumeroInvalido { linea: usize, campo: String, valor: String },
}

impl fmt::Display for ErrorCsv {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ErrorCsv::Formato { linea, contenido } => {
                write!(f, "Línea {linea} mal formada: '{contenido}'")
            }
            ErrorCsv::NumeroInvalido { linea, campo, valor } => {
                write!(f, "Línea {linea}, campo '{campo}' inválido: '{valor}'")
            }
        }
    }
}

#[derive(Debug, Clone, Copy)]
struct Medicion {
    tiempo: f64,
    temperatura: f64,
}

fn parsear_fila(numero_linea: usize, linea: &str) -> Result<Medicion, ErrorCsv> {
    let columnas: Vec<&str> = linea.split(',').map(str::trim).collect();
    if columnas.len() != 2 {
        return Err(ErrorCsv::Formato {
            linea: numero_linea,
            contenido: linea.to_string(),
        });
    }

    let tiempo = columnas[0]
        .parse::<f64>()
        .map_err(|_| ErrorCsv::NumeroInvalido {
            linea: numero_linea,
            campo: "tiempo".to_string(),
            valor: columnas[0].to_string(),
        })?;

    let temperatura = columnas[1]
        .parse::<f64>()
        .map_err(|_| ErrorCsv::NumeroInvalido {
            linea: numero_linea,
            campo: "temperatura".to_string(),
            valor: columnas[1].to_string(),
        })?;

    if !tiempo.is_finite() || !temperatura.is_finite() {
        return Err(ErrorCsv::NumeroInvalido {
            linea: numero_linea,
            campo: "tiempo/temperatura".to_string(),
            valor: linea.to_string(),
        });
    }

    Ok(Medicion { tiempo, temperatura })
}

fn cargar_csv(contenido: &str) -> (Vec<Medicion>, Vec<ErrorCsv>) {
    let mut validas = Vec::new();
    let mut errores = Vec::new();

    for (idx, linea) in contenido.lines().enumerate() {
        let numero_linea = idx + 1;
        // Saltar encabezado o líneas vacías
        if numero_linea == 1 || linea.trim().is_empty() {
            continue;
        }

        match parsear_fila(numero_linea, linea) {
            Ok(m) => validas.push(m),
            Err(e) => errores.push(e),
        }
    }

    (validas, errores)
}

fn main() {
    let muestra = "\
tiempo,temperatura
0.0,21.5
1.0,22.1
2.0,N/A
3.0,22.8
";

    let (validas, errores) = cargar_csv(muestra);
    println!("Filas válidas: {}", validas.len());
    for err in errores {
        eprintln!("Advertencia -> {err}");
    }
}
```

## 4. IA vs. Rust (el peligro de limpiar datos en silencio)

Cuando le pides a una IA un script para cargar un CSV, es muy común que agregue cosas como `errors="coerce"`, `fillna(0)` o un `try/except: pass` que se traga las filas malas. El resultado es una gráfica bonita hecha con datos mutilados o sesgados.

En Rust:
1. **`Result<T, E>` obliga a decidir**: ignorar un error no es el comportamiento por defecto.
2. **Los errores conservan contexto**: saber que falló la línea 4 en el campo `temperatura` con valor `'N/A'` te permite auditar el origen del dato.
3. **Separar `validas` de `errores`** te deja reportar cuántas muestras quedaron fuera antes de calcular una media o ajustar una curva.

## Micro-reto

1. Agrega una regla de dominio en `parsear_fila`: rechaza temperaturas menores a `-273.15` usando una nueva variante `FueraDeRango` en `ErrorCsv`.
2. Escribe un `#[test]` que verifique que `cargar_csv` con una fila `"2.0,N/A"` devuelve exactamente `1` error y no entra en pánico.