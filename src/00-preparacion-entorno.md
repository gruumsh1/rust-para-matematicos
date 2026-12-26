# Preparación del entorno: antes de tu primera suma

Tienes dos formas de empezar:

1. **En el navegador (sin instalar nada):** usa el *Rust Playground* para probar ejemplos cortos al instante.
2. **En tu equipo (recomendado):** instala `rustup` y `cargo` para crear proyectos y correr pruebas.

## Instalación con `rustup`

### Linux y macOS

Abre una terminal y ejecuta:

```bash
curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs) | sh
```

Después de recargar la terminal (o ejecutar `source "$HOME/.cargo/env"`), verifica la instalación:

```bash
rustc --version
cargo --version
```

### Windows

1. Descarga y ejecuta `rustup-init.exe` desde el sitio oficial de Rust.
2. Sigue el asistente (si pide herramientas de compilación C++, instálalas o acepta las predeterminadas).
3. Abre PowerShell y verifica la instalación:

```powershell
rustc --version
cargo --version
```

## Tu primer proyecto

```bash
cargo new primera_suma
cd primera_suma
cargo run
```
