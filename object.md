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
 * Clone a dict shallowly.
 */
const cloneShallowly: <T extends {}>(dict: T) => T;

/**
 * Clone a dict deeply.
 * (A simple, recursive implementation.)
 */
const cloneDeeply: <T extends {}>(dict: T) => T;
```
