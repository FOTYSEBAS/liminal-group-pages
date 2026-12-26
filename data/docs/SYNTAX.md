# LIM3x 0.1 — Referencia del lenguaje

LIM3x es el lenguaje interpretado de LIM4. Los mods se escriben en archivos UTF-8 con extensión `.lim3x`.

## Primer programa

```lim3x
let level = Game.getLevel()
if (level == 0) {
    log("Inicio")
}
```

## Valores y variables

Existen números, cadenas, booleanos (`true`, `false`), `null`, arrays, objetos y funciones. Las cadenas aceptan comillas simples o dobles. Las instrucciones se separan con saltos de línea o punto y coma.

```lim3x
const MAX = 10
let count = 0
let names = ["agua", "arena"]
let settings = { enabled: true }
count = count + 1
```

`let` permite reasignar; `const` impide reasignar el nombre. Los nombres tienen alcance léxico. Los comentarios de línea empiezan con `//` y los de bloque usan `/* ... */`.

## Funciones

```lim3x
function sum(a, b) {
    return a + b
}
let result = sum(2, 3)
```

La cantidad de argumentos debe coincidir con la declaración. Sin `return`, una función devuelve `null`. Usa `export` para exponer una función desde un módulo.

## Condiciones y bucles

```lim3x
if (count > 0) {
    log("Positivo")
} else if (count == 0) {
    log("Cero")
} else {
    log("Negativo")
}

while (count < 3) {
    count = count + 1
}

for (let i = 0; i < 3; i = i + 1) {
    log(i)
}

foreach (let name in names) {
    log(name)
}
```

Las condiciones deben ser booleanas. `foreach` admite arrays y cadenas. `break` termina el bucle y `continue` pasa a la siguiente iteración.

## Operadores

- Aritméticos: `+`, `-`, `*`, `/`, `%`. La suma admite dos números o dos cadenas. Dividir entre cero produce un error.
- Comparación: `==`, `!=`, `===`, `!==`, `<`, `<=`, `>`, `>=`. La igualdad usa comparación estricta.
- Lógicos: `&&`, `||`, `!`.
- Asignación: `=`, `+=`, `-=`, `*=`, `/=`.

## Arrays y objetos

```lim3x
let player = { level: 0, inventory: [] }
player.level = 1
player.inventory[0] = "water"
```

Accede a propiedades con punto o corchetes y a elementos de arrays con corchetes. El runtime bloquea ciertos nombres sensibles de propiedades.

## Módulos

Archivo `helpers.lim3x`:

```lim3x
namespace "Example.Helpers"
export function sum(a, b) {
    return a + b
}
```

Archivo que lo importa:

```lim3x
import "./helpers.lim3x"
let total = Example.Helpers.sum(2, 3)
```

Las rutas son relativas al archivo importador. Cada módulo importado necesita un namespace y se ejecuta en su propio alcance. Solo los elementos exportados se exponen por el namespace; sus definiciones de contenido también se integran en el mod. Se detectan ciclos y se reutilizan módulos cargados durante esa carga.

## Declaraciones de contenido

```lim3x
material "water" {
    name: "Agua"
    function generate() {
        return Random.integer(0, 2)
    }
}
item "water_pack" {
    name: "Paquete de agua"
}
recipe "pack_water" {
    inputs: { water: 2 }
    outputs: { water_pack: 1 }
}
```

Tipos reconocidos: `material`, `item`, `recipe`, `level`, `entity`, `event`. El generador de material devuelve un entero no negativo. Las cantidades de recetas deben ser enteros positivos al fabricar.

Los niveles, entidades y eventos declarados se registran como definiciones; no crean automáticamente transiciones, aparición de entidades, IA ni comportamiento de eventos.

## Límites

El evaluador limita instrucciones y profundidad de llamadas. No implementa clases, excepciones, funciones asíncronas, switch, destructuración ni anotaciones de tipos. Estos límites no constituyen un aislamiento de seguridad robusto.

Consulta [API](./API.md) y [Mods](./MODS.md).
