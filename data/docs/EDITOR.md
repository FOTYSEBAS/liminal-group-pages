# LIM4 Studio — Guía de uso

Abre [LIM4 Studio](https://fotysebas.github.io/liminal-group-pages/editor.html). El editor se sirve desde GitHub Pages.

## Acceso

Introduce un Personal Access Token de GitHub con acceso de escritura a `FOTYSEBAS/liminal-group`. El editor verifica el usuario y el acceso al repositorio. El navegador guarda la sesión localmente durante un máximo de 30 días; el token puede caducar o revocarse antes.

No compartas el token. En equipos compartidos, cierra sesión al terminar. El token se almacena en el navegador: usa un dispositivo de confianza.

## Interfaz

- **Explorador:** navega por archivos y carpetas del repositorio. Permite crear, abrir, renombrar y eliminar entradas.
- **Área central:** alterna entre Nodos y LIM3x.
- **Inspector:** edita el nodo seleccionado.
- **Terminal y Problemas:** panel inferior plegable para probar y revisar errores.
- **Publicación:** propiedades y vista previa plegables.

## Editar con nodos

Abre la biblioteca de nodos y añade un material, objeto, receta, evento, condición o mensaje. Selecciona un nodo para editar su código en el inspector. Puedes moverlo o eliminarlo.

Los nodos contienen fragmentos LIM3x. Las conexiones visuales representan la secuencia de los bloques; no son un sistema de ejecución independiente.

## Editar código

Selecciona LIM3x para editar texto directamente. El editor ofrece resaltado y sugerencias contextuales. Tab acepta una sugerencia y Escape la cierra. Al volver desde código a nodos, el código puede quedar en un único bloque de código sin procesar.

## Archivos y borradores

Selecciona un archivo en el explorador para abrirlo. Guarda el archivo en GitHub con el control de guardado. Ctrl+S o Cmd+S guarda el borrador local. El borrador se conserva en el navegador y no equivale a publicar.

Al eliminar una carpeta, también se eliminan sus contenidos. Revisa la ruta antes de confirmar. Las carpetas vacías pueden representarse mediante `.gitkeep`.

## Validación y pruebas

Abre **Problemas** para ver errores de sintaxis y su ubicación. Abre **Terminal** para ejecutar:

- `help`: lista de comandos.
- `clear`: limpia la salida.
- `validate`: analiza la sintaxis actual.
- `run`: ejecuta el mod en una partida temporal.
- `level`: muestra el nivel de prueba.
- `inventory`: muestra el inventario de prueba.
- `explore`: explora en la partida temporal; ejecuta `run` primero.

La prueba no modifica la partida real. Una sintaxis válida no garantiza que toda la lógica funcione.

## Publicar

Completa el nombre, ID y versión del mod. Revisa la vista previa y pulsa publicar. El editor crea un commit con el manifiesto, el código y el índice actualizado. Comprueba el resultado de los workflows antes de probar la versión pública.

## Si falla

- **Token inválido:** comprueba caducidad y acceso al repositorio privado.
- **Error de permisos:** verifica permiso Contents de lectura y escritura.
- **Problemas de sintaxis:** consulta archivo y línea en el panel Problemas.
- **Publicación pendiente:** revisa GitHub Actions; un commit no garantiza que Pages ya se haya actualizado.
- **Borrador ausente:** se guarda en el navegador actual, no se sincroniza automáticamente.
