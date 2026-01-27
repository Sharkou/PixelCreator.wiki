Initialize a new `Renderer`

```js
import { Renderer } from '/src/core/renderer.js';

const renderer = new Renderer();
```

## Parameters

| Name   | Type   | Description |
|------|--------|-------------|
| width | `number` | `Renderer` width |
| height | `number` | `Renderer` height  |
| parent | `Element` | The DOM `Element` parent of `Renderer` |
| pause | `boolean` | Is the game paused? |
| inspector | `boolean` | Are we in the editor's inspector? |

---

## Properties

### [`width`](###width)

Get `Renderer` width

**Parameters**

| Name | Type |
|------|------|
| width | `number` |

**Exemple**

```js
const width = renderer.width;
```

### [`height`](###width)

Get `Renderer` height

**Parameters**

| Name | Type |
|------|------|
| height | `number` |

**Exemple**

```js
const height = renderer.height;
```

### [`ratio`](###ratio)

The ratio of the `Renderer` relative to the `Camera`

**Parameters**

| Name | Type |
|------|------|
| ratio | `number` |

**Exemple**

```js
const ratio = renderer.ratio;
```

### [`parent`](###parent)

The `Renderer` DOM `Element` parent

**Parameters**

| Name | Type |
|------|------|
| parent | `Element` |

**Exemple**

```js
const canvas = document.getElementById('canvas');
const renderer = new Renderer(canvas.clientWidth, canvas.clientHeight, canvas);
console.log(renderer.parent); // return canvas
```

### [`pause`](###pause)

Return `true` if the game `Renderer` is paused

**Parameters**

| Name | Type |
|------|------|
| pause | `boolean` |

### [`canvas`](###canvas)

The `HTMLCanvasElement` of the `Renderer`

**Parameters**

| Name | Type |
|------|------|
| canvas | `HTMLCanvasElement` |

```js
const canvas = renderer.canvas;
```

### [`ctx`](###ctx)

The `CanvasRenderingContext2D` of the `Renderer`

**Parameters**

| Name | Type |
|------|------|
| ctx | `HTMLCanvasElement` |

```js
const ctx = renderer.ctx;
```

### [`main`](###main)

Get current `Renderer`

**Parameters**

| Name | Type |
|------|------|
| main | `Renderer` |

```js
const currentRenderer = renderer.main;
```

---

## Methods

### [`update()`](###update())

`update` is called every frame while `Object` is `active`
> *Do not modify this method.*

**Exemple**

```js
import { Time } from '/src/time/time.js';

export class Accelerator {
    
    /**
     * Initialize the component
     * @constructor
     * @param {number} speed - the speed in degree
     */
    constructor(speed = 1) {
        this.speed = speed;
    }
    
    /**
     * Update the component
     * @update
     * @param {Object} self - The container object
     */
    update(self) {
        self.speed = this.speed * Time.deltaTime;
    }
}
```

### [`draw()`](###draw())

`draw` is called every frame while `Object` is `visible`
> *Do not modify this method.*

**Exemple**

```js
export class Aura {
    
    /**
     * Initialize the component
     * @constructor
     * @param {number} intensity - the intensity of aura lighting
     */
    constructor(intensity  = 1) {
        this.intensity = intensity;
    }
    
    /**
     * Draw the component
     * @draw
     * @param {Object} self - The container object
     */
    draw(self) {
        self.setAura(this.aura);
    }
}
```

### [`addComponent()`](###addComponent())

Add the `Object` component

**Parameters**

| Name | Type | Return |
|------|------|--------|
| component | `Component` | `void` |

**Exemple**

```js
let circle = new Object();
circle.addComponent(new Circle('#CC8844', 0.6));
scene.add(circle);
```

### [`removeComponent()`](###removeComponent())

Remove the `Object` component

**Parameters**

| Name | Type | Return |
|------|------|--------|
| component | `Component` | `void` |

**Exemple**

```js
let creeper = new Object();
creeper.removeComponent(Explode);
```

### [`addChild()`](###addChild())

Add child to `Object`

**Parameters**

| Name | Type | Return |
|------|------|--------|
| child | `Object` | `void` |

**Exemple**

```js
let parent = new Object('Parent');
let child = new Object('Child');
parent.addChild(child);
```

### [`removeChild()`](###removeChild())

Remove child from `Object`

**Parameters**

| Name | Type | Return |
|------|------|--------|
| child | `Object` | `void` |

**Exemple**

```js
let parent = new Object('Parent');
let child = new Object('Child');
parent.addChild(child);
parent.removeChild(child);
```

### [`contains()`](###contains())

Contains the `Object` component

**Parameters**

| Name | Type | Return |
|------|------|--------|
| component | `Component` | `boolean` |

**Exemple**

```js
let circle = new Object();
let circleComponent = new Circle();
circle.addComponent(circleComponent);
if (circle.contains(circleComponent)) {
    return true;
}
```

### [`translate()`](###translate())

Translate an `Object` using coordinates (x, y)

**Parameters**

| Name | Type | Return |
|------|------|--------|
| x | `number` | `void` |
| y | `number` | `void` |

**Exemple**

```js
let player = new Object();
player.translate(1, 0);
```

### [`rotate()`](###rotate())

Rotate the `Object` by angle (in degrees)

**Parameters**

| Name | Type | Return |
|------|------|--------|
| angle | `number` | `void` |

**Exemple**

```js
let player = new Object();
player.rotate(60);
```

### [`copy()`](###copy())

Copy the `Object` properties

**Parameters**

| Name | Type | Return |
|------|------|--------|
| object | `Object` | `void` |

**Exemple**

```js
for (let id in scene.objects) {
    let obj = new Object();
    obj.copy(scene.objects[id]);
    scene.add(obj);
}
```

### [`detectMouse()`](###detectMouse())

Detect `Mouse` hover

**Parameters**

| Name | Type | Return |
|------|------|--------|
| x | `number` | `boolean` |
| y | `number` | `boolean` |

**Exemple**

```js
if (obj.detectMouse(Mouse.x, Mouse.y)) {
    Dnd.hovering = true;
}
```

### [`detectSide()`](###detectSide())

Detect the sides for resizing the editor

**Parameters**

| Name | Type | Return |
|------|------|--------|
| x | `number` | `string` |
| y | `number` | `string` |

**Exemple**

```js
if (obj.detectMouse(Mouse.x, Mouse.y)) {
    Dnd.resize = obj.detectSide(Mouse.x, Mouse.y);
}
```

### [`select()`](###select())

Select `Object` in editor with `Mouse`

**Parameters**

| Name | Type | Return |
|------|------|--------|
| context | `Context` | `void` |

**Exemple**

```js
if (obj === scene.current && !obj.lock) {
    obj.select(this.ctx);
}
```

### [`createImage()`](###createImage())

Create image of the `Object`

**Parameters**

| Name | Type | Return |
|------|------|--------|
| context | `Context` | `Image` |

**Exemple**

```js
let obj = new Object();
obj.addComponent(new Light());
let img = obj.createImage();
```