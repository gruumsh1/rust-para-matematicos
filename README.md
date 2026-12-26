# Rust para Matemáticas e Ingeniería

Guía práctica en `mdBook` enfocada en auditar código (incluyendo código generado por IA) usando el sistema de tipos de Rust, manejo explícito de errores (`Option`/`Result`), `newtypes` para unidades físicas y pruebas unitarias.

## Estructura del libro

### Parte I — Fundamentos
- **Capítulo 1:** Tu primera suma
- **Capítulo 2:** Números, fórmulas y precisión
- **Capítulo 3:** Tu primera calculadora
- **Capítulo 4:** Decisiones y repeticiones

### Parte II — Modelado y auditoría
- **Capítulo 5:** Funciones
- **Capítulo 6:** Vectores y mediciones
- **Capítulo 7:** Errores del compilador
- **Capítulo 8:** Structs, enums y newtypes
- **Capítulo 9:** Errores y CSV

### Apéndices
- **Apéndice A:** Glosario visual
- **Apéndice B:** Migración de Python a Rust
- **Apéndice C:** Checklist de auditoría para código con IA

## Compilación y verificación

```bash
rm -rf book && mdbook build
