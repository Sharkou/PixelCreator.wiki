Initialize a new Object.

```js
new Object()
```

## Parameters
### Parameters

| Name   | Type   | Description |
|------|--------|-------------|
| name | `string` | `Object` name |
| x    | `number` | `Object` x-coordinate position |
| y    | `number` | `Object` y-coordinate position |
| width | `number` | `Object` width |
| height | `number` | `Object` height |
| layer | `number` | `Object` layer (z-index) |

---

##### PROPERTIES

| Name | Type |
|-----|------|
| id | `string` |
| name | `string` |
| tag | `string` |
| x | `number` |
| y | `number` |
| width | `number` |
| height | `number` |
| layer | `number` |
| active | `boolean` |
| visible | `boolean` |
| lock | `boolean` |
| static | `boolean` |
| rotation | `number` |
| scale | `Vector` |
| childs | `Array` |
| components | `Array` |

---

##### METHODS

| Name | Return |
|-----|------|
| update() | `void` |
| draw() | `void` |
| addComponent(component: `Object`) | `this` |
| removeComponent(component: <code>Object</code>) | `this` |
| addChild(child: <code>Object</code>) | `void` |
| removeChild(child: <code>Object</code>) | `void` |
| contain(component: <code>Object</code>) | `boolean` |
| translate(x: <code>number</code>, y: <code>number</code>) | `void` |
| rotate(angle: <code>number</code>) | `void` |
| scale(scale: <code>number</code>) | `void` |
| copy(obj: <code>Object</code>) | `void` |
| onCollision(other: <code>Object</code>) | `void` |
| onCollisionExit(other: <code>Object</code>) | `void` |
| detectMouse(x: <code>number</code>, y: <code>number</code>) | `boolean` |
| detectSide(x: <code>number</code>, y: <code>number</code>) | `string` |
| select(ctx: <code>CanvasRenderingContext2D</code>) | `void` |
| createImage(ctx: <code>CanvasRenderingContext2D</code>) | `Image` |

## Properties

### Object.id

Get unique identifier of `Object`.
> *Do not modify this property.*

##### EXAMPLE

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