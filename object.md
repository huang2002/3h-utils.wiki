# object

```ts
/**
 * Type of {@link merge}.
 */
interface Merge {
    (...objects: []): {};
    <T>(...objects: [T]): T;
    <T, U>(...objects: [T, U]): T & U;
    <T, U, V>(...objects: [T, U, V]): T & U & V;
    <T, U, V, W>(...objects: [T, U, V, W]): T & U & V & W;
    (...objects: any[]): any;
}

/**
 * Merge the given objects into a new one.
 */
const merge: Merge;

/**
 * Returns `Object.prototype.toString.call(value) === '[object Object]'`.
 */
const isDict: (value: unknown) => value is Record<any, any>;

/**
 * Clone an object shallowly.
 */
const cloneShallowly: <T>(object: T) => T;

/**
 * Clone an object deeply.
 * (A simple, recursive implementation.)
 */
const cloneDeeply: <T>(object: T) => T;
```
