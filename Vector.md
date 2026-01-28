# Vector

Create a new vector for physics, movement, and transformations

```javascript
import { Vector } from '/src/math/vector.js';

const velocity = new Vector(1, 0);
const position = new Vector(100, 200);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| x | number | The x component (default: 0) |
| y | number | The y component (default: 0) |
| z | number | The z-index for depth sorting (default: 0) |

> ℹ️ The `z` component is used only for **z-index ordering** (depth sorting). The engine is strictly 2D.

---

## Properties

### x

The x component of the vector

| Type | Description |
| --- | --- |
| number | X value |

---

### y

The y component of the vector

| Type | Description |
| --- | --- |
| number | Y value |

---

### z

The z component (depth sorting only)

| Type | Description |
| --- | --- |
| number | Z-index value |

---

## Methods

### clone()

Create a copy of this vector

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector with the same components |

**Exemple**

```javascript
const copy = velocity.clone();
```

---

### copy()

Copy values from another vector

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The vector to copy from |

**Exemple**

```javascript
position.copy(targetPosition);
```

---

### set()

Set vector components

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| x | number | The x component |
| y | number | The y component |
| z | number | The z component (optional, default: 0) |

**Exemple**

```javascript
velocity.set(5, 3);
```

---

### add()

Add another vector to this vector

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The vector to add |

**Exemple**

```javascript
position.add(velocity);
```

---

### sub()

Subtract another vector from this vector

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The vector to subtract |

**Exemple**

```javascript
const direction = target.clone().sub(position);
```

---

### mult()

Multiply this vector by a scalar

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| scalar | number | The scalar value |

**Exemple**

```javascript
velocity.mult(2); // Double speed
```

---

### div()

Divide this vector by a scalar

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| scalar | number | The scalar value |

**Exemple**

```javascript
velocity.div(2); // Half speed
```

---

### mag()

Calculate the magnitude (length) of this vector

**Return**

| Type | Description |
| --- | --- |
| number | The magnitude |

**Exemple**

```javascript
const speed = velocity.mag();
```

---

### magSq()

Calculate the squared magnitude (faster, no sqrt)

**Return**

| Type | Description |
| --- | --- |
| number | The squared magnitude |

**Exemple**

```javascript
if (velocity.magSq() > maxSpeed * maxSpeed) {
    // Too fast
}
```

---

### normalize()

Normalize this vector (make it unit length)

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Exemple**

```javascript
const direction = velocity.clone().normalize();
```

---

### setMag()

Set the magnitude of this vector

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| len | number | The new magnitude |

**Exemple**

```javascript
velocity.setMag(5); // Set speed to 5
```

---

### limit()

Limit the magnitude of this vector

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| max | number | The maximum magnitude |

**Exemple**

```javascript
velocity.limit(10); // Cap speed at 10
```

---

### dot()

Calculate the dot product with another vector

**Return**

| Type | Description |
| --- | --- |
| number | The dot product |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The other vector |

**Exemple**

```javascript
const alignment = velocity.dot(targetDirection);
```

---

### cross()

Calculate the cross product with another vector (3D)

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector representing the cross product |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The other vector |

---

### dist()

Calculate the distance to another vector

**Return**

| Type | Description |
| --- | --- |
| number | The distance |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The other vector |

**Exemple**

```javascript
const distance = player.position.dist(enemy.position);
```

---

### distSq()

Calculate the squared distance to another vector (faster)

**Return**

| Type | Description |
| --- | --- |
| number | The squared distance |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The other vector |

**Exemple**

```javascript
if (position.distSq(target) < range * range) {
    // In range
}
```

---

### heading()

Calculate the angle of this vector (2D)

**Return**

| Type | Description |
| --- | --- |
| number | The angle in radians |

**Exemple**

```javascript
const angle = velocity.heading();
```

---

### rotate()

Rotate this vector by an angle (2D)

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| angle | number | The angle in radians |

**Exemple**

```javascript
velocity.rotate(Math.PI / 4); // Rotate 45 degrees
```

---

### angleBetween()

Calculate the angle between this vector and another

**Return**

| Type | Description |
| --- | --- |
| number | The angle in radians |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The other vector |

---

### lerp()

Linear interpolation to another vector

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The target vector |
| t | number | The interpolation factor (0-1) |

**Exemple**

```javascript
position.lerp(target, 0.1); // Smooth movement
```

---

### reflect()

Reflect this vector off a surface with the given normal

**Return**

| Type | Description |
| --- | --- |
| Vector | This vector for chaining |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| normal | Vector | The surface normal |

**Exemple**

```javascript
velocity.reflect(wallNormal); // Bounce off wall
```

---

### toArray()

Convert to array

**Return**

| Type | Description |
| --- | --- |
| Array | Array [x, y, z] |

---

### toString()

Convert to string

**Return**

| Type | Description |
| --- | --- |
| string | String representation |

**Exemple**

```javascript
console.log(position.toString()); // "Vector(100, 200, 0)"
```

---

### equals()

Check equality with another vector

**Return**

| Type | Description |
| --- | --- |
| boolean | True if equal |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v | Vector | The other vector |

---

## Static Methods

### Vector.fromAngle()

Create a vector from an angle (2D)

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| angle | number | The angle in radians |
| length | number | The magnitude (default: 1) |

**Exemple**

```javascript
const direction = Vector.fromAngle(Math.PI / 2); // Pointing up
const velocity = Vector.fromAngle(angle, speed);
```

---

### Vector.random2D()

Create a random 2D unit vector

**Return**

| Type | Description |
| --- | --- |
| Vector | A new random unit vector |

---

### Vector.add()

Add two vectors (static)

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v1 | Vector | First vector |
| v2 | Vector | Second vector |

---

### Vector.sub()

Subtract two vectors (static)

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v1 | Vector | First vector |
| v2 | Vector | Second vector |

---

### Vector.dist()

Calculate distance between two vectors (static)

**Return**

| Type | Description |
| --- | --- |
| number | The distance |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v1 | Vector | First vector |
| v2 | Vector | Second vector |

---

### Vector.lerp()

Interpolate between two vectors (static)

**Return**

| Type | Description |
| --- | --- |
| Vector | A new interpolated vector |

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| v1 | Vector | Start vector |
| v2 | Vector | End vector |
| t | number | Interpolation factor (0-1) |

---

### Vector.zero()

Create a zero vector

**Return**

| Type | Description |
| --- | --- |
| Vector | A new zero vector (0, 0, 0) |

---

### Vector.one()

Create a one vector

**Return**

| Type | Description |
| --- | --- |
| Vector | A new one vector (1, 1, 1) |

---

### Vector.up()

Get the up direction vector

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector (0, -1, 0) |

---

### Vector.down()

Get the down direction vector

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector (0, 1, 0) |

---

### Vector.left()

Get the left direction vector

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector (-1, 0, 0) |

---

### Vector.right()

Get the right direction vector

**Return**

| Type | Description |
| --- | --- |
| Vector | A new vector (1, 0, 0) |

---

© 2026 Pixel Creator 🚀 – [Website](https://pixelcreator.io/) | [GitHub](https://github.com/Sharkou/PixelCreator) | [Wiki](https://github.com/Sharkou/PixelCreator/wiki) | [Contributing](https://github.com/Sharkou/PixelCreator/blob/master/CONTRIBUTING.md) | [Guide](https://github.com/Sharkou/PixelCreator/wiki/Guide) | [Discord](https://discord.gg/X8scDNX) | [License](https://github.com/Sharkou/PixelCreator/blob/master/LICENSE.md)
