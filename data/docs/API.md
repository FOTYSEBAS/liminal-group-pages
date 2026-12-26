# API de LIM4 — Referencia

La API está disponible como nombres globales en cada mod. El almacenamiento queda separado por ID de mod.

## Game
- `Game.getLevel()`: nivel actual.
- `Game.setLevel(level)`: establece un entero no negativo y emite `level:changed`.
- `Game.getExplorationCount()`: exploraciones completadas.
- `Game.getState()`: instantánea con nivel, exploraciones e inventario.
- `Game.getMaterial/getItem/getRecipe/getEntity/getLevelDefinition(id)`: consulta definiciones directamente.
- `Game.getMaterials/getItems/getEntities/getRecipes/getLevels()`: devuelve listas de definiciones registradas.
- `Game.getCounts()`: cantidades de contenido, espacios ocupados del inventario y unidades totales.

## Random
- `Random.next()`: número entre 0 y 1.
- `Random.integer(min, max)`: entero inclusivo.
- `Random.chance(probability)`: booleano con probabilidad entre 0 y 1.
- `Random.pick(array)`: elemento aleatorio o `null` si está vacío.

## Inventory
- `Inventory.add(id, amount = 1)`, `Inventory.remove(id, amount = 1)`.
- `Inventory.get(id)`, `getEntry(id)`, `has(id)`, `canRemove(id, amount = 1)`.
- `getIds()`, `count()` (cantidad total), `getAll()`, `addMany({id: amount})`, `clear()`.

## Contenido
- `Materials.has/get/getIds/count`.
- `Items.has/get/getIds/count`.
- `Entities.has/get`.
- `Recipes.has/get/getIds/count/craft(id, count = 1)`.
- `Levels.has/get/getIds`.
Los métodos `get` devuelven la definición o `null`. Registrar una entidad o nivel no los instancia ni cambia automáticamente el mundo.

## Inyección de contenido
- `Content.register(type, id, data)`: registra un `item`, `entity`, `recipe`, `level` o `event`; para materiales valida que incluyan `generate`.
- `Content.registerMaterial(id, data)`: registra un material con función `generate`.
- `Content.registerItem/registerEntity/registerRecipe/registerLevel(id, data)`: accesos directos.
- `Content.registerMany(type, [[id, data], ...])`: registra varios elementos del mismo tipo en una operación.
La API valida duplicados y emite eventos de registro. Los tipos admitidos son `material`, `item`, `entity`, `recipe`, `level` y `event`.

## Arrays\n`isArray`, `length`, `first`, `last`, `includes`, `indexOf`, `slice`, `concat`, `reverse`, `sort`, `unique`, `flatten`, `chunk`, `range`, `sum`, `average`. `sort` devuelve una copia y acepta `asc` o `desc`; `range(start, end, step = 1)` excluye el límite final.\n\n## Dict\n`create`, `isDict`, `has(dict,key)`, `get(dict,key,fallback=null)`, `set(dict,key,value)`, `remove(dict,key)`, `keys`, `values`, `entries`, `size`, `merge(...dicts)`, `clone(dict)`. También puedes usar objetos `{ key: value }` y acceder con `dict.key` o `dict[variable]`.\n\n## Utils y Random
- `Utils.clamp(value, min, max)`, `lerp(start, end, amount)`, `map(value, inMin, inMax, outMin, outMax)`.
- `Utils.round(value, decimals = 0)`, `sum(array)`, `average(array)`, `unique(array)`, `shuffle(array)`.
- `Random.float(min = 0, max = 1)`, `next()`, `integer(min, max)`, `chance(probability)`, `pick(array)`, `shuffle(array)`.
- `Random.weighted(entries)`: selección ponderada; acepta pares `[valor, peso]` u objetos `{value, weight}`.\n- `Random.sample(array, count = 1)`: muestra aleatoria sin repetición.\n- `Random.normal(mean = 0, deviation = 1)`: distribución normal.

## Storage
Almacenamiento persistente en el navegador y aislado por mod. Si localStorage no está disponible, funciona en memoria durante la sesión.
- `Storage.get(key, fallback = null)`, `Storage.set(key, value)`.
- `Storage.has(key)`, `Storage.remove(key)`, `Storage.keys()`, `Storage.clear()`.
Claves de hasta 128 caracteres; valores JSON de hasta 100 KB.

## Events
- `Events.on(name, callback)`: escucha cada emisión y devuelve una función para cancelar.
- `Events.once(name, callback)`: escucha una sola vez.
- `Events.off(name, callback)`: elimina esa función de escucha.
- `Events.emit(name, payload = {})`: emite un evento incluyendo el ID del mod.
- `Events.listenerCount(name)`: cantidad de escuchas activas; `Events.clear()`: elimina las escuchas registradas por ese mod.
Eventos de contenido: `content:registering`, `material:registered`, `item:registered`, `level:registered`, `entity:registered`, `recipe:registered`, `event:registered`, `content:registered`.
Eventos de inventario: `inventory:changed`, `inventory:item-added`, `inventory:item-removed`, `inventory:cleared`.
Eventos de juego: `game:state-changed`, `game:state-restored`, `level:changing`, `level:changed`, `player:exploration-started`, `player:explored`, `player:exploration-completed`.
Eventos de recetas y guardado: `recipe:crafting`, `recipe:crafted`, `recipe:failed`, `save:created`, `save:loading`, `save:loaded`.
Los eventos antiguos se conservan; los nuevos amplían la API.

## Ejemplo

```lim3x
namespace "Example.Extended"

let visits = Storage.get("visits", 0)
Storage.set("visits", visits + 1)

Events.once("player:explored", function(payload) {
    log("Exploración:", payload.exploration)
})

if (Random.chance(0.25)) {
    Inventory.add("rare_material", Random.integer(1, 2))
}

log("Nivel:", Game.getState().level)
log("Materiales:", Materials.count(), "Inventario:", Inventory.count())
Events.on("inventory:item-added", function(payload) {
    log("Nuevo objeto:", payload.id, payload.total)
})
```

`log(...values)` escribe en la consola del navegador. El evaluador mantiene límites de instrucciones y profundidad; los mods se ejecutan en el navegador, así que usa solo mods de confianza.

## API ampliada

### State
- `State.get(key, fallback = null)`, `has(key)`, `set(key, value)`, `update(key, updater, fallback = null)`.
- `delete(key)`, `keys()`, `entries()`, `clear()`.
- `watch(key, callback, options = {})`: observa cambios y devuelve un unsubscribe. Usa `null` como clave para observar todo.
- `transaction(callback)`: agrupa cambios; si el callback falla, revierte el estado y no emite los cambios pendientes.
El estado es temporal y aislado por mod. Para persistencia usa Storage.

### Cache
- `Cache.set(key, value, ttl = 0)`, `get(key, fallback = null)`, `has(key)`, `delete(key)`.
- `clear()`, `keys()`, `size()`, `prune()`.
TTL se expresa en milisegundos; 0 no expira. Máximo 500 entradas por mod.

### Scheduler
- `Scheduler.timeout(callback, delay = 0, ...args)`.
- `Scheduler.interval(callback, delay = 1000, ...args)`, `every(delay, callback, ...args)`.
- `cancel(id)`, `clear()`, `has(id)`, `list()`, `count()`.
- `sleep(delay)`, `debounce(callback, delay)`, `throttle(callback, delay)`.
Cada mod tiene un máximo de 100 tareas activas. Se cancelan automáticamente al descargar el mod.

### Validation
- `Validation.validate(value, schema)`: devuelve validez y errores.
- `Validation.is(value, schema)`: devuelve boolean.
- `Validation.assert(value, schema, message)`: lanza un error si no cumple el esquema.
Admite tipos, enum, límites numéricos, longitudes, límites de arrays, items, required y properties.

### Eventos avanzados
- `Events.onAny(callback, options)`: escucha todos los eventos.
- `Events.onceMany(names, callback, options)`: escucha varios eventos una sola vez.
- `Events.onMany(names, callback, options)`: escucha varios eventos.
- `Events.emitAsync(name, payload, options)`, `emitCancelable(name, payload)`, `emitBatch(batch, options)`.
- `Events.waitFor(name, options)`: espera un evento, con timeout y filtro opcional.
- `Events.listeners(name)`, `listenerCount(name)`, `names()`, `has(name)`, `off(name, callback)`, `clear()`.

### Inventario y consultas
- `Inventory.set(id, amount)`: ajusta la cantidad a un valor absoluto.
- `Inventory.transfer(fromId, toId, amount = 1)`: mueve unidades entre IDs.
- `Game.getSnapshot()`: snapshot serializable de nivel, inventario y contadores.
- `Game.getContent(type, id)`: consulta un registro por tipo e ID.
- `Entities.getIds/count/all()`, `Levels.count/all()`.

Los callbacks de eventos reciben un payload que incluye el ID del mod emisor. Los eventos avanzados mantienen compatibilidad con los métodos anteriores.


### Clases y funciones
- `Class.define(name, constructor, methods, parent)`, `Class.extend(parent, name, constructor, methods)`.
- `Class.create(classOrName, ...args)`, `get(name)`, `names()`, `isInstance(instance, classOrName)`, `getName(instance)`, `hasMethod(instance, name)`, `call(instance, name, ...args)`.
- `Functions.call/identity/noop/once/memoize/compose/pipe/partial/retry`.
- `Types.of/isArray/isObject/isNull/isNumber/isInteger/isString/isBoolean/isFunction/isEmpty`.
- `Strings.length/upper/lower/trim/trimStart/trimEnd/includes/startsWith/endsWith/split/replace/replaceAll/slice/substring/padStart/padEnd/repeat/charAt/indexOf/lastIndexOf`.

Las clases son definiciones dinámicas administradas por LIM3x. Los métodos reciben la instancia como primer argumento y pueden heredarse o sobrescribirse.
