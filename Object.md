Initialize a new Object.

```js
new Object()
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

```js
Object.id
```

Get unique identifier of `Object`.
> *Do not modify this property.*

#### Exemple

```js
import { Object } from '/src/core/object.js';

let obj = new Object('New Object', 0, 0, 20, 20, 0);
console.log(obj.id);
```

### Object.name

Get name of `Object`

##### EXAMPLE

```js
let particleSystem = new Object();
particleSystem.name = 'Particle System';
```

### Object.x

Get x position of `Object`

##### EXAMPLE

```js
let player = new Object();
player.x += 1;
```

### Object.y

Get y position of `Object`

##### EXAMPLE

```js
let player = new Object();
player.y += 1;
```