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

### id : `string`

Get `Object` unique identifier
> *Do not modify this property.*

**Exemple**

```js
let obj = new Object('New Object', 0, 0, 20, 20, 0);
console.log(obj.id);
```

### name

Get `Object` name

**Exemple**

```js
let particleSystem = new Object();
particleSystem.name = 'Particle System';
```

### x

Get `Object` x-coordinate position

**Exemple**

```js
let player = new Object();
player.x += 1;
```

### y

Get `Object` y-coordinate position

**Exemple**

```js
let player = new Object();
player.y += 1;
```

### width

Get `Object` width

**Exemple**

```js
let player = new Object();
player.width = 200;
```

### height

Get `Object` height

**Exemple**

```js
let player = new Object();
player.height = 150;
```

### layer

Get `Object` layer (z-index)

**Exemple**

```js
let player = new Object();
player.height = 150;
```

### active

Activate `Object`

**Exemple**

```js
let hud = new Object();
hud.active = false;
```