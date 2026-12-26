# Arquitectura de LIM4 y LIM3x

## Componentes

- **LIM4:** motor del juego, estado, inventario, exploración y fabricación.
- **LIM3x:** lenguaje interpretado que ejecuta los scripts de los mods.
- **Mod loader:** descubre paquetes, valida manifiestos, resuelve dependencias y registra contenido.
- **LIM4 Studio:** IDE web para editar, validar, probar y publicar mods.

## Rutas principales

- `src/lim3x/`: lexer, parser, evaluador y carga de módulos.
- `src/lim4/game.js`: estado y API del juego.
- `src/lim4/events.js`: bus de eventos.
- `src/lim4/mod-loader.js`: descubrimiento y carga.
- `src/lim4/save-store.js`: persistencia local.
- `src/main.js`: interfaz de terminal.
- `src/editor.js` y `src/editor.css`: Studio.
- `data/mods/`: índice, manifiestos y código de mods.
- `tests/`: pruebas del lenguaje, motor y cargador.

## Flujo de carga

1. LIM4 lee `data/mods/index.json`.
2. Descarga y valida los manifiestos.
3. Comprueba versiones, IDs y dependencias.
4. Ordena los mods y ejecuta sus entradas LIM3x.
5. Registra las definiciones y comunica los errores.

Si un mod falla, se eliminan sus listeners y se omiten los mods que dependen de él.

## Flujo de exploración

El motor ejecuta los generadores de materiales, valida sus resultados y actualiza el inventario. Emite eventos para comunicar los cambios y activar el guardado automático.

## Eventos y persistencia

El bus permite suscripciones, emisiones y cancelaciones. Los errores de listeners se aíslan. El guardado versión 1 contiene nivel, contador de exploraciones e inventario y se almacena en el navegador.

## Publicación

Studio escribe en el repositorio privado mediante la API de GitHub. Los workflows construyen y publican la salida pública. La interfaz pública se aloja en GitHub Pages.

## Límites actuales

No hay sistema completo de mundos, transiciones de nivel, aparición o IA de entidades. Las declaraciones de nivel, entidad y evento registran definiciones, no comportamiento automático. Tampoco hay un sistema de permisos por mod ni un sandbox robusto para código hostil.

## Compatibilidad

El cargador acepta LIM3x ^0.1 o 0.1.0 y API ^1.0 o 1.0.0. Consulta [Mods](./MODS.md) para el manifiesto y [API](./API.md) para las funciones disponibles.
