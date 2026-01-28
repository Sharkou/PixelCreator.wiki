Core `System` static class synchronizing the engine

```js
import { System } from '/src/core/system.js';
```

---

## Static Properties

### [`events`](###events)

Get events array

**Exemple**

```js
System.events[e].push(fn); // add event listener function
```
> *Do not use this static property directly.*

---

## Static Methods

### [`createID()`](###createID())

Create unique ID

**Return**

| Name | Type | Description |
|------|------|--------|
| ID | `string` | The unique ID |

**Exemple**

```js
let obj = new Object();
obj.id = System.createID(); // reset ID
```

### [`random()`](###random())

Generate random number between a and b

**Return**

| Name | Type | Description |
|------|------|--------|
| random | `number` | The generated random number |

**Parameters**

| Name | Type | Description |
|------|------|--------|
| a | `number` | The first number |
| b | `number` | The second number |

**Exemple**

```js
const rng = System.random(0, 10);
```

### [`render()`](###render())

Render the `Scene`

| Return |
|--------|
| `void` |

**Parameters**

| Name | Type | Description |
|------|------|--------|
| scene | `Scene` | The renderer scene |
| camera | `Camera` | The renderer camera |

**Exemple**

```js
function loop() {
    window.requestAnimationFrame(loop);    
    renderer.render(scene, camera);
}
```

### [`clear()`](###clear())

Clear the `canvas`

| Return |
|--------|
| `void` |

**Parameters**

| Name | Type | Description |
|------|------|--------|
| color | `string` | The clear color |

**Exemple**

```js
renderer.clear('#000000');
```

### [`resize()`](###resize())

Resize the `canvas`

| Return |
|--------|
| `void` |

**Parameters**

| Name | Type | Description |
|------|------|--------|
| width | `number` | The resize width |
| height | `number` | The resize height |

**Exemple**

```js
window.onresize = function() {
    renderer.resize(canvas.clientWidth, canvas.clientHeight);
};
```