Initialize a new `Object`

```js
import { Object } from '/src/core/object.js';

new Object();
```

## Parameters

| Name   | Type   | Description |
|------|--------|-------------|
| name | `string` | `Object` name |
| x    | `number` | `Object` x-coordinate position |
| y    | `number` | `Object` y-coordinate position |
| width | `number` | `Object` width |
| height | `number` | `Object` height |
| layer | `number` | `Object` layer (z-index) |

---

## Properties

### Object.id

Get `Object` unique identifier
> *Do not modify this property.*

#### Exemple

```js
let obj = new Object('New Object', 0, 0, 20, 20, 0);
console.log(obj.id);
```

### Object.name

Get `Object` name

<summary>Exemple</summary>

```js
let particleSystem = new Object();
particleSystem.name = 'Particle System';
```

### Object.x

Get `Object` x-coordinate position

#### Exemple

```js
let player = new Object();
player.x += 1;
```

### Object.y

Get `Object` y-coordinate position

#### Exemple

```js
let player = new Object();
player.y += 1;
```

### Object.width

Get `Object` width

#### Exemple

```js
let player = new Object();
player.width = 200;
```

### Object.height

Get `Object` height

#### Exemple

```js
let player = new Object();
player.height = 150;
```

### Object.layer

Get `Object` layer (z-index)

#### Exemple

```js
let player = new Object();
player.height = 150;
```

### Object.active

Activate `Object`

#### Exemple

```js
let hud = new Object();
hud.active = false;
```