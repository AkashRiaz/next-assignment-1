## What are Generics ?

Generics in TS allow developers to create reusable component that can work with multiple data types while maintaining type safety. Generics are widely used in function, classes and interfaces for building reusable and adaptable code.

```typescript generics function
const genericFunction = <T>(params: T): T => {
  return params;
};
```
Here T is the placeholder for the type.

## How Generics work?

When we create a function or class using generics, we define a placeholder for the type that will be used when the function is invoked or the class is instantiated. This placeholder is then substituted with a specific type when used.

## Reusable components: 

With generics, we can write a single, reusable function or class that works with any type.
heres ts ensures type safety:
 - Flexibility: We can create components that work with any type, whether its number, string or even a more complex structure like an object and array.
 - type safety: Even though the component is generic, the compiler knows the specific type being used. So it checks at compile time to ensure that we are only passing compatible types.

## Conclusion:

Generics are powerful because they allow:

Write flexible and reusable code that can handle different data types.
Ensure type safety, so the compiler helps prevent errors related to type mismatches.
Increase maintainability, as we can write generic components that are easy to reuse and extend.