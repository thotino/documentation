# Diff `never` vs `void`
In TS, `void` and `never` are both return types that signify a lack of a return value.

## `void`
This means that the function finishes, but returns no meaningful data. `void` is used for functions that perform side effects but return nothing.
Example: 
```ts
function noop() {
    return;
}
// The inferred return type is void 
```
But `void` is not the same as `undefined`. `void` as a return type for functions can produce some unusual, but expected behavior. Contextual function type with a `void` return type (`type voidFunc = () => void`), can return any other value but it will be ignored.

## `never`
The function never finishes: it throws an error or runs infinitely.
`never` indicates that the function cannot complete. It effectively terminates the program execution.
Example: 
```ts
function fail(msg: string): never {
    throw new Error(msg);
}
```
`never` also appears when TS detemines there's nothing left in a union.
Example:
```ts
function fn(x: string | number) {
    if (typeof x === "string") {}
    else if (typeof x === "number") {}
    else { x; } // x has type never
}
```

## Key differences: `void` vs. `never`
`void` returns nothing, while `never` never returns.

Source: 
* [Article from Medium](https://medium.com/@navidbarsalari/mastering-typescript-never-vs-void-the-return-type-trap-518e8c069342)