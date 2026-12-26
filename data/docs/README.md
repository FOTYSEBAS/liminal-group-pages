# Documentación de LIM4

## Por dónde empezar

1. [LIM4 Studio](./EDITOR.md): entrar, editar y probar.
2. [Mods](./MODS.md): estructura, manifiesto y publicación.
3. [LIM3x](./SYNTAX.md): sintaxis y ejemplos del lenguaje.
4. [API de LIM4](./API.md): funciones disponibles para mods.
5. [Arquitectura](./ARCHITECTURE.md): componentes internos y límites.

## Terminal del juego

Escribe `help` para consultar los comandos disponibles:

- `level`: muestra el nivel actual.
- `explore`: ejecuta una exploración y obtiene materiales.
- `inventory`: muestra el inventario.

La partida se guarda localmente en el navegador. La terminal de Studio es independiente y permite validar y probar un mod en una partida temporal.

## Convenciones

Los ejemplos LIM3x usan archivos `.lim3x`. Los ejemplos JSON son manifiestos o índices de mods. Los nombres de funciones y comandos se escriben tal como los reconoce el motor, aunque las explicaciones estén en español.

Consulta los límites de cada sección antes de asumir que una declaración implementa una mecánica completa.
