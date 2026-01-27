Initialize a new `Camera` component

```js
import { Camera } from '/src/core/camera.js';

const viewport = new Object('Viewport', 0, 0, canvas.clientWidth, canvas.clientHeight);
viewport.addComponent(new Camera('#272727'));
```

---

## Parameters

| Name   | Type   | Description |
|------|--------|-------------|
| name | `string` | The `Camera` name |
| x | `number` | The `Camera` x-coordinate position |
| y | `number` | The `Camera` y-coordinate position |
| width | `number` | The `Camera` width |
| height | `number` | The `Camera` height |
| background | `string` | The background color |
| max_x | `number` | The x-limit for the camera's position |
| max_y | `number` | The y-limit for the camera's position |

---

## Static Properties

### [`main`](###main)

Get the main `Camera`

**Parameters**

| Name | Type |
|------|------|
| main | `boolean` |

**Exemple**

```js
const mainCamera = Camera.main;
```