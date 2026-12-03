# Type Aliases vs Interface in TypeScript

## Introduction

When learning TypeScript, one of the first things we notice is that both `type` and `interface` can be used to define the shape of an object. At first they look almost the same, but there are a few clear differences that help us decide which one to use.

## Main Differences

An `interface` is mainly used for objects and classes. One special thing about `interface` is that if you write two interfaces with the same name, TypeScript automatically merges them together. You can also extend one interface from another using the `extends` keyword.

```ts
interface Student {
  name: string;
  age: number;
}

interface GradStudent extends Student {
  thesisTopic: string;
}
```

On the other hand, a `type` alias is more flexible. You can use `type` not only for objects, but also for primitive types, union types, intersection types, and tuples. An `interface` cannot do unions or tuples directly. Also, a `type` cannot be declared twice with the same name.

```ts
type UserId = string | number;
type Point = [number, number];
type Teacher = Student & { subject: string };
```

## When to Use Which

I prefer using `interface` when working with object shapes or classes, because `extends` is clean and easy to read. I use `type` whenever I need a union type, a tuple, or when combining multiple types with `&`.

## Conclusion

Both `type` and `interface` are very useful in TypeScript. Knowing when to use each one makes our code much cleaner and easier to understand.
