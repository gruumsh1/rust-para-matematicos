# Capítulo 8: Estructuras, *enums* y *newtypes* (unidades sin costo)

Uno de los errores más caros en ingeniería es representar magnitudes físicas como simples `f64` sueltos: nada impide sumar metros con segundos, pasar una presión en bar donde se esperaba pascales o confundir un identificador con un conteo. En Rust, el sistema de tipos te permite modelar el dominio sin pagar sobrecosto en tiempo de ejecución.

## 1. `struct`: agrupar datos con sentido

Una estructura reúne campos relacionados bajo un mismo contrato:

```rust
#[derive(Debug, Clone, Copy)]
struct Punto2D {
    x: f64,
    y: f64,
}

impl Punto2D {
    fn distancia_origen(&self) -> f64 {
        self.x.hypot(self.y)
    }
}

fn main() {
    let p = Punto2D { x: 3.0, y: 4.0 };
    println!("||p|| = {}", p.distancia_origen());
}
```

## 2. *Newtypes* (tupla-struct de un campo): blindar unidades

El patrón *newtype* envuelve un tipo primitivo dentro de una estructura de un solo campo. El compilador impide mezclar unidades distintas, pero el binario final suele optimizarlo a cero costo extra:

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
struct Metros(f64);

#[derive(Debug, Clone, Copy, PartialEq)]
struct Segundos(f64);

fn velocidad_media(distancia: Metros, tiempo: Segundos) -> Option<f64> {
    if tiempo.0 <= 0.0 || !tiempo.0.is_finite() || !distancia.0.is_finite() {
        return None;
    }
    Some(distancia.0 / tiempo.0)
}

fn main() {
    let d = Metros(120.0);
    let t = Segundos(15.0);

    // Si pasas `t` donde va `Metros`, el compilador rechaza el código.
    if let Some(v) = velocidad_media(d, t) {
        println!("v = {v:.2} m/s");
    }
}
```

## 3. `enum`: estados válidos por construcción

En lugar de usar banderas booleanas contradictorias o cadenas mágicas, un `enum` representa de forma explícita los estados o modos permitidos de un cálculo:

```rust
#[derive(Debug)]
enum EstadoConvergencia {
    Convergio { iteraciones: u32, residuo: f64 },
    MaxIteraciones { residuo: f64 },
    Divergio,
}

fn main() {
    let estado = EstadoConvergencia::Convergio {
        iteraciones: 12,
        residuo: 4.2e-9,
    };

    match estado {
        EstadoConvergencia::Convergio { iteraciones, residuo } => {
            println!("OK en {iteraciones} iteraciones (residuo={residuo:.1e})");
        }
        EstadoConvergencia::MaxIteraciones { residuo } => {
            println!("Tope alcanzado con residuo={residuo:.1e}");
        }
        EstadoConvergencia::Divergio => println!("La iteración divergió"),
    }
}
```

## 4. IA vs. Rust (estados imposibles)

Es habitual que código generado por IA devuelva una tupla `(resultado, ok, mensaje)` donde `ok` es `false` pero `resultado` sigue valiendo `0.0` (pareciendo un dato válido). Con *newtypes* y `enum`s haces que los estados inválidos sean más difíciles —o imposibles— de construir.

## Micro-reto

1. Crea los *newtypes* `Celsius(f64)` y `Kelvin(f64)` con un método `a_kelvin(self) -> Option<Kelvin>` que rechace temperaturas por debajo del cero absoluto.
2. Añade una variante `NoFinito` a `EstadoConvergencia` y actualiza el `match` para cubrirla.