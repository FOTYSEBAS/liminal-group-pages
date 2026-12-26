# Crear y cargar mods

Un mod es un paquete con un manifiesto JSON y un archivo de entrada LIM3x. El contenido vanilla también se carga como mod.

## Estructura

```text
data/mods/
  index.json
  example.my_mod/
    mod.json
    main.lim3x
```

## Manifiesto

```json
{
  "id": "example.my_mod",
  "name": "Mi mod",
  "version": "1.0.0",
  "lim3x": "^0.1",
  "api": "^1.0",
  "entry": "main.lim3x",
  "dependencies": []
}
```

- `id`: único, de 3 a 64 caracteres; minúsculas, números, puntos, guiones y guiones bajos. Debe empezar por letra minúscula o número.
- `name`: nombre visible.
- `version`: tres componentes numéricos, por ejemplo 1.0.0.
- `entry`: ruta relativa al archivo .lim3x.
- `lim3x`: opcional; valores aceptados ^0.1 o 0.1.0.
- `api`: opcional; valores aceptados ^1.0 o 1.0.0.
- `dependencies`: lista de IDs que deben cargarse antes; por defecto vacía.

No se permiten rutas absolutas ni segmentos `..` en las rutas de entrada.

## Índice

`data/mods/index.json` contiene rutas relativas a su ubicación:

```json
{
  "mods": [
    "core/materials/mod.json",
    "example.my_mod/mod.json"
  ]
}
```

Añade el manifiesto al índice para que el cargador lo descubra.

## Ejemplo de contenido

```lim3x
namespace "Example.MyMod"
export material "water" {
    name: "Agua"
    function generate() {
        return Random.integer(0, 2)
    }
}
```

Usa IDs que no colisionen con los de otros mods. Durante `explore`, cada generador de material devuelve un entero no negativo.

```lim3x
item "water_pack" {
    name: "Paquete de agua"
}
recipe "pack_water" {
    inputs: { water: 2 }
    outputs: { water_pack: 1 }
}
```

La receta consume ingredientes solo si hay suficientes. Se puede intentar fabricar mediante `Recipes.craft("pack_water", 1)`.

## Carga y errores

El cargador valida manifiestos y compatibilidad, ordena dependencias y registra el contenido. Los IDs duplicados, las dependencias ausentes y los ciclos son errores. Si un mod falla, sus dependientes se omiten. La interfaz de juego muestra una advertencia si hay mods que no pudieron cargarse. El informe detallado está disponible en el cargador; la terminal del juego no implementa actualmente un comando `mods`.

## Publicación

En LIM4 Studio, inicia sesión con un token de GitHub autorizado, configura el ID, nombre y versión, valida el código y publica. El flujo de publicación escribe el manifiesto, el código principal y el índice en el repositorio. Comprueba después el resultado de GitHub Actions.

## Confianza

Los mods se ejecutan en el navegador. El límite de instrucciones y profundidad no es un sandbox de seguridad robusto. Carga solo código de confianza.
