# Apéndice C: Lista de verificación para auditar código de IA en Rust

Un modelo de lenguaje puede redactar sintaxis de Rust muy convincente, pero **no asume responsabilidad matemática ni operativa**. Usa esta lista antes de aceptar un módulo, un cálculo o un lector de datos generado por IA.

## 1. Tipos, unidades y dominios

* [ ] **Sin `f64` desnudos en magnitudes críticas:** ¿las variables con unidades (metros, segundos, pascales, temperatura) están protegidas con *newtypes* o documentadas en su frontera?
* [ ] **Rangos enteros explícitos:** ¿se revisó si `u8`, `u32`, `i64` o `usize` pueden desbordarse (`checked_*`, `saturating_*` o `try_into`)?
* [ ] **Dominio matemático verificado:** ¿se rechazan entradas fuera de soporte (raíces negativas en reales, logaritmos $\le 0$, denominadores cercanos a cero)?
* [ ] **Finitud comprobada:** ¿se filtran o reportan `NaN` e `±inf` antes de sumar, promediar o comparar?

## 2. Manejo de errores y fronteras externas

* [ ] **Cero `unwrap()` / `expect()` ocultos en datos externos:** ¿archivos, CSV, argumentos CLI o respuestas de red devuelven `Result<T, E>`?
* [ ] **Sin limpieza silenciosa:** ¿el código evita convertir filas corruptas en `0.0` o tragarse fallos con bloques vacíos?
* [ ] **Contexto en los fallos:** ¿los errores conservan pista útil (número de línea, nombre de campo, valor recibido)?
* [ ] **Casos vacíos cubiertos:** ¿funciones sobre colecciones (`media`, `min`, `max`, `varianza`) manejan `len() == 0` o `len() < 2`?

## 3. Precisión numérica y comparaciones

* [ ] **Sin `==` directo en flotantes calculados:** ¿las comparaciones usan tolerancia absoluta/relativa ($\varepsilon$)?
* [ ] **Convenciones estadísticas explícitas:** ¿queda claro si una desviación es muestral (`n - 1`) o poblacional (`n`)?
* [ ] **Ordenamiento consciente de `NaN`:** ¿se usa `total_cmp` o una clave explícita en lugar de asumir orden total?

## 4. Memoria, concurrencia y dependencias

* [ ] **Préstamos mínimos:** ¿las funciones toman `&[T]` o `&T` cuando no necesitan poseer ni mutar la colección?
* [ ] **Sin `unsafe` sin justificar:** si aparece un bloque `unsafe`, ¿existe un comentario con el invariante exacto que garantiza seguridad de memoria?
* [ ] **Dependencias auditadas:** ¿cada *crate* sugerido por la IA es real, necesario y está fijado en `Cargo.toml`?

## 5. Pruebas y compilación obligatorias

Ejecuta estos cuatro controles antes de dar por bueno el cambio:

```bash
cargo check
cargo clippy --all-targets
cargo test
mdbook build
```

## Regla de cierre

Si no puedes explicar **por qué** una fórmula o una rama de error es correcta en tu dominio, el código todavía es un borrador, no un resultado auditable.