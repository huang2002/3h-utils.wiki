# timer

```ts
/**
 * Type of throttle wrappers.
 * (When invocation gap is less than specific value,
 * the callback won't be invoked
 * and `undefined` will be returned.)
 */
type ThrottleWrapper<T extends (...args: any) => any> = ((...args: Parameters<T>) => ReturnType<T> | undefined) & {
    throttleGap: number;
};

/**
 * Create a throttle wrapper.
 */
const throttle: <T extends (...args: any) => any>(gap: number, callback: T) => ThrottleWrapper<T>;

/**
 * Type of debounce wrappers.
 * (Invokes the callback after specific timeout.
 * Duplicate invocation resets the timer.)
 */
type DebounceWrapper<T extends (...args: any) => any> = ((...args: Parameters<T>) => void) & {
    debounceTimeout: number;
};

/**
 * Create a debounce wrapper.
 */
const debounce: <T extends (...args: any) => any>(timeout: number, callback: T) => DebounceWrapper<T>;
```
