# math

```ts
/**
 * Returns a random number between the given bounds.
 */
const random: (floor: number, ceiling: number) => number;

/**
 * Clamps x into range [min, max].
 */
const clamp: (x: number, min: number, max: number) => number;

/**
 * Returns `begin + (end - begin) * k`.
 */
const interpolate: (begin: number, end: number, k: number) => number;

/**
 * degrees -> radians
 */
const deg2rad: (deg: number) => number;

/**
 * radians -> degrees
 */
const rad2deg: (rad: number) => number;

/**
 * Returns the quadratic sum of the given values.
 */
const quadraticSum: (...values: number[]) => number;
```
