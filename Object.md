Initialize a new `Object`

```js
import { Object } from '/src/core/object.js';

const obj = new Object();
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

### id

Get `Object` identifier : `string`
> *Do not modify this property.*

**Exemple**

```js
const playerId = player.id;
```

### name

Get `Object` name : `string`

**Exemple**

```js
particleSystem.name = 'Particle System';
```

### tag

Get `Object` tag : `string`

**Exemple**

```js
zombie.tag = 'enemy';
```

### x

Get `Object` x-coordinate position : `number`

**Exemple**

```js
player.x += 1;
```

### y

Get `Object` y-coordinate position : `number`

**Exemple**

```js
player.y += 1;
```

### width

Get `Object` width : `number`

**Exemple**

```js
player.width = 200;
```

### height

Get `Object` height : `number`

**Exemple**

```js
player.height = 150;
```

### layer

Get `Object` layer (z-index) : `number`

**Exemple**

```js
player.height = 150;
```

### active

Get `Object` active status : `boolean`

**Exemple**

```js
hud.active;
```

### visible

Get `Object` visible status : `boolean`

**Exemple**

```js
player.visible;
```

### lock

Get `Object` locking status : `boolean`

**Exemple**

```js
door.lock;
```

### static

Get `Object` static status : `boolean`

**Exemple**

```js
if (light.static) {
    return;
}
```

### rotation

Get `Object` rotation degree : `Vector`

**Exemple**

```js
player.target(enemy.rotation);
```

### scaling

Get `Object` scaling percentage : `Vector`

**Parameters**

| Name | Type |
|------|------|
| childs | `Array` |

**Exemple**

```js
if (boss.scaling > 2) {
    boss.changeStatus("angry");
}
```

### childs

Get the array `Object` childs

**Exemple**

```js
player.childs.push(new Weapon());
```

### components

Get the array `Object` components

**Parameters**

| Name | Type |
|------|------|
| components | `Array` |

**Exemple**

```js
const playerName = player.components.name; // || player.components['name'];
```

---

## Methods

### update()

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

### draw()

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

### addComponent()

Add the `Object` component

**Parameters**

| Name   | Type   | Return|
|------|--------|-------------|
| component | `component` | `void` |

**Exemple**

```js
let circle = new Object();
circle.addComponent(new Circle('#CC8844', 0.6));
scene.add(circle);
```

### removeComponent()

Remove the `Object` component

**Parameters**

| Name   | Type   | Return|
|------|--------|-------------|
| component | `component` | `void` |

**Exemple**

```js
let circle = new Object();
circle.addComponent(new Circle('#CC8844', 0.6));
scene.add(circle);
```