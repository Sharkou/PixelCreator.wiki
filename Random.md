# Random

Initialize a seeded pseudo-random number generator with Perlin noise support

```javascript
import { Random } from '/src/math/random.js';

const rng = new Random('my-seed');
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| seedString | string \| number | The seed string or number |

## Properties

### seed

The initial seed value (converted to uint32)

| Name | Type |
| --- | --- |
| seed | number |

```javascript
const seed = rng.seed;
```

### state

The current state of the generator

| Name | Type |
| --- | --- |
| state | number |

```javascript
const state = rng.state;
```

### permutation

The permutation table used for Perlin noise (512 values)

| Name | Type |
| --- | --- |
| permutation | Uint8Array |

```javascript
const perm = rng.permutation;
```

## Methods

### next()

Generate the next pseudo-random number using Mulberry32 algorithm

| Return | |
| --- | --- |
| number | A random float between 0 (inclusive) and 1 (exclusive) |

```javascript
const value = rng.next(); // 0.0 to 0.999...
```

### int()

Get a random integer between min and max (inclusive)

| Return | |
| --- | --- |
| number | The generated random integer |

| Name | Type | Description |
| --- | --- | --- |
| min | number | The minimum value (default: 0) |
| max | number | The maximum value (default: 100) |

```javascript
const dice = rng.int(1, 6); // 1 to 6
const percent = rng.int(0, 100); // 0 to 100
```

### float()

Get a random float between min and max

| Return | |
| --- | --- |
| number | The generated random float |

| Name | Type | Description |
| --- | --- | --- |
| min | number | The minimum value (default: 0) |
| max | number | The maximum value (default: 1) |

```javascript
const value = rng.float(0, 10); // 0.0 to 10.0
const normalized = rng.float(); // 0.0 to 1.0
```

### chance()

Determine if an event occurs based on probability

| Return | |
| --- | --- |
| boolean | True if the event occurs, false otherwise |

| Name | Type | Description |
| --- | --- | --- |
| probability | number | The probability from 0 to 1 (default: 0.5) |

```javascript
if (rng.chance(0.25)) {
    console.log('25% chance event occurred!');
}
```

### pick()

Pick a random element from an array

| Return | |
| --- | --- |
| * | A random element from the array |

| Name | Type | Description |
| --- | --- | --- |
| array | Array | The array to pick from |

```javascript
const colors = ['red', 'green', 'blue'];
const color = rng.pick(colors); // 'red', 'green', or 'blue'
```

### shuffle()

Shuffle an array in place using Fisher-Yates algorithm

| Return | |
| --- | --- |
| Array | The shuffled array |

| Name | Type | Description |
| --- | --- | --- |
| array | Array | The array to shuffle |

```javascript
const cards = [1, 2, 3, 4, 5];
rng.shuffle(cards); // [3, 1, 5, 2, 4] (example)
```

### gaussian()

Generate a random number with Gaussian (normal) distribution using Box-Muller transform

| Return | |
| --- | --- |
| number | A random number from the normal distribution |

| Name | Type | Description |
| --- | --- | --- |
| mean | number | The mean of the distribution (default: 0) |
| stdDev | number | The standard deviation (default: 1) |

```javascript
const iq = rng.gaussian(100, 15); // IQ distribution
const height = rng.gaussian(170, 10); // Height in cm
```

### reset()

Reset the generator to its initial state

| Return | |
| --- | --- |
| Random | The random instance for chaining |

```javascript
rng.reset(); // Restart the sequence from the beginning
```

### noise()

Generate 1D/2D/3D Perlin noise

| Return | |
| --- | --- |
| number | Noise value between -1 and 1 |

| Name | Type | Description |
| --- | --- | --- |
| x | number | X coordinate |
| y | number | Y coordinate (default: 0) |
| z | number | Z coordinate (default: 0) |

```javascript
// 1D noise
const value1D = rng.noise(x * 0.1);

// 2D noise (terrain, textures)
const value2D = rng.noise(x * 0.05, y * 0.05);

// 3D noise (volumetric, animated)
const value3D = rng.noise(x * 0.1, y * 0.1, time * 0.5);
```

### fbm()

Generate fractal Brownian motion (fBm) noise with multiple octaves for more natural-looking results

| Return | |
| --- | --- |
| number | Noise value approximately between -1 and 1 |

| Name | Type | Description |
| --- | --- | --- |
| x | number | X coordinate |
| y | number | Y coordinate (default: 0) |
| z | number | Z coordinate (default: 0) |
| octaves | number | Number of octaves (default: 4) |
| lacunarity | number | Frequency multiplier per octave (default: 2) |
| persistence | number | Amplitude multiplier per octave (default: 0.5) |

```javascript
// Terrain generation
const elevation = rng.fbm(x * 0.02, y * 0.02, 0, 6, 2, 0.5);

// Cloud texture
const cloud = rng.fbm(x * 0.01, y * 0.01, time, 4, 2.5, 0.4);
```

## Examples

### Terrain Generation

```javascript
const rng = new Random('world-seed');
const width = 256;
const height = 256;

for (let y = 0; y < height; y++) {
    for (let x = 0; x < width; x++) {
        const elevation = rng.fbm(x * 0.02, y * 0.02, 0, 6);
        const normalized = (elevation + 1) / 2; // 0 to 1
        
        if (normalized < 0.4) {
            // Water
        } else if (normalized < 0.6) {
            // Sand/Beach
        } else if (normalized < 0.8) {
            // Grass
        } else {
            // Mountain
        }
    }
}
```

### Reproducible Random Events

```javascript
const rng = new Random('player-123');

// Same seed = same sequence every time
const loot = rng.pick(['sword', 'shield', 'potion']);
const damage = rng.int(10, 20);
const criticalHit = rng.chance(0.15);

// Reset to replay the same sequence
rng.reset();
```

### Procedural Animation

```javascript
function animate(time) {
    const rng = new Random('anim');
    
    for (let i = 0; i < particles.length; i++) {
        const offset = rng.noise(i * 0.5, time * 0.001);
        particles[i].y += offset * 2;
    }
    
    requestAnimationFrame(animate);
}
```
