# Capítulo 1: Fundamentos Numéricos en Rust: Precisión, Memoria y Error

Para quienes nos movemos en el ámbito de las matemáticas y la ingeniería, existe una brecha fundamental entre la teoría pura y la implementación computacional. En el papel, trabajamos con el conjunto de los números reales $\mathbb{R}$, un espacio continuo e infinito. En la computadora, trabajamos con subconjuntos finitos y discretos. 

Rust, como lenguaje de sistemas, no oculta esta realidad. Al contrario, expone las características del hardware de forma explícita, lo que permite a la persona desarrolladora tomar decisiones informadas sobre precisión, rendimiento y estabilidad numérica.

En este capítulo, exploraremos cómo Rust representa los números, cómo maneja los límites de la aritmética computacional y cómo evitar las trampas clásicas del error numérico.

## 1.1 La brecha entre $\mathbb{R}$ y la Aritmética de Máquina

En matemáticas puras, la suma es asociativa: $(a + b) + c = a + (b + c)$. En la aritmética de punto flotante de una computadora, esta propiedad **no se cumple**. 

Las computadoras modernas utilizan el estándar **IEEE 754** para representar números reales. Este estándar define un conjunto finito de números de punto flotante $\mathbb{F}$, caracterizado por:
- Una base $\beta$ (generalmente 2 en hardware moderno).
- Una precisión $p$ (número de dígitos en la mantisa).
- Un rango de exponentes $[e_{min}, e_{max}]$.

Cualquier número real $x$ que no pertenezca a $\mathbb{F}$ debe ser aproximado por un número de máquina $fl(x)$. El error de redondeo unitario, o **épsilon de máquina** ($\epsilon$), es la cota superior del error relativo al redondear.

En Rust, podemos calcular el épsilon de máquina para diferentes precisiones de la siguiente manera:

```rust
fn main() {
    // Épsilon de máquina para f32 (precisión simple)
    let epsilon_f32 = f32::EPSILON;
    // Épsilon de máquina para f64 (precisión doble)
    let epsilon_f64 = f64::EPSILON;

    println!("Épsilon para f32: {:.10e}", epsilon_f32);
    println!("Épsilon para f64: {:.10e}", epsilon_f64);
    
    // Demostración de la no asociatividad
    let a: f64 = 1e16;
    let b: f64 = 1.0;
    let c: f64 = -1e16;

    let res1 = (a + b) + c;
    let res2 = a + (b + c);

    println!("(a + b) + c = {}", res1); // Resultado: 0.0
    println!("a + (b + c) = {}", res2); // Resultado: 1.0
}
