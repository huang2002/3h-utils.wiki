# array

```ts
/**
 * Insert an element at specific index of the array.
 * (Throws if `index < 0 || index > array.length`.)
 */
const insertElement: <T>(array: T[], index: number, element: T) => void;

/**
 * Remove specific element(s) from the array.
 * (Default count: `Math.max(0, array.length - start)`;
 * throws if `start < 0 || count < 0 || start + count > array.length`.)
 */
const removeElements: (array: any[], start: number, count?: number) => void;

/**
 * Try to fit the given index into range [0, arraySize).
 * (Throws if `index < -arraySize || index >= arraySize`.)
 */
const clampIndex: (index: number, arraySize: number) => number;

/**
 * Pick a random element from the given array.
 * (Throws if `array.length === 0`.)
 */
const pick: <T>(array: T[]) => T;

/**
 * A stable in-place sorting function.
 * (Swaps two elements when `compare` returns a positive number.)
 */
const sort: <T>(array: T[], compare: (a: T, b: T) => number) => void;

/**
 * Shuffle the array elements in place.
 */
const shuffle: <T>(array: T[]) => void;

/**
 * Get an array containing the unique elements
 * of the given array.
 */
const unique: <T>(array: T[]) => T[];
```
