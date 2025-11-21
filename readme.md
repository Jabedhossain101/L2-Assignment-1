TypeScript Concepts Explained
✨ 1. Differences Between Interfaces and Types in TypeScript

In TypeScript, both interfaces and type aliases are used to define the shape or structure of data. Although they look similar, they differ in several important ways.

🔹 Interface

Primarily used to define object shapes.

Interfaces can be extended using extends.

Multiple interfaces with the same name will automatically merge (declaration merging).

Widely used in APIs and object-oriented patterns.

🔹 Type Alias

Can represent any type: primitives, unions, tuples, functions, objects, etc.

Types cannot be merged once defined.

Often used when more advanced type composition is needed (e.g., unions or intersections).

📝 Example
interface User {
  name: string;
  age: number;
}

type ID = string | number;

✔️ Summary
Feature	Interface	Type
Can describe objects	✓	✓
Supports union types	✗	✓
Declaration merging	✓	✗
Extensible	✓	✓
✨ 2. Difference Between any, unknown, and never

TypeScript provides several special utility types to improve type safety. Among them, any, unknown, and never serve very different purposes.

🔹 any

The most flexible and unsafe type.

Disables all type checking.

Use only when absolutely necessary.

let value: any = 10;
value = "Hello"; // allowed
value = true;    // allowed

🔹 unknown

Similar to any in that it can store any value.

But unlike any, you must perform type checking before using the value.

Much safer than any.

let data: unknown = "Hello";

if (typeof data === "string") {
  console.log(data.toUpperCase());
}

🔹 never

Represents values that should never occur.

Used for functions that never return (e.g., always throws an error or runs infinite loops).

function throwError(message: string): never {
  throw new Error(message);
}

✔️ Summary
Type	Description	Safety
any	Accepts any value; no restrictions	❌ Least safe
unknown	Accepts any value but requires checks	✅ Safe
never	Represents no possible value	–