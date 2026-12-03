# Combining Union and Intersection Types in TypeScript

## Introduction

In TypeScript, Union (`|`) and Intersection (`&`) types are two very helpful features for building flexible data types. A Union type means a value can be one type OR another. An Intersection type means a value must combine all properties from multiple types together. Using both of them together is very useful in real projects.

## Practical Example

Imagine we are building a simple system for an online store. Every user has a basic profile, and each user also has a specific role like `"admin"` or `"customer"`. We can use a Union type for the role and an Intersection type to combine the user details with their role and account status.

```ts
type UserRole = "admin" | "customer" | "seller";

type BasicUser = {
  id: number;
  name: string;
  email: string;
};

type AccountInfo = {
  role: UserRole;
  isActive: boolean;
};

type StoreUser = BasicUser & AccountInfo;

const user1: StoreUser = {
  id: 101,
  name: "Hasan",
  email: "hasan@example.com",
  role: "admin",
  isActive: true,
};
```

Here, `UserRole` uses a Union (`|`) so the `role` property can only be one of three allowed string values. Then `StoreUser` uses an Intersection (`&`) to merge `BasicUser` and `AccountInfo` into one complete type. If we forget any property or pass an invalid role, TypeScript catches the mistake right away.

## Conclusion

Combining Union and Intersection types lets us keep our types small, reusable, and easy to manage. Unions give us safe choices, and Intersections let us join types together cleanly.