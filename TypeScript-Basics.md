# TypeScript Basics Guide
TypeScript is JavaScript, but with more features that help determine the types of a value. This helps your code editor show you types and helpful information when you hover over a variable, helping prevent certain kinds of bugs.

## 1. Primitive Types
TypeScript supports primitive types like `number`, `string`, `boolean`, `null`, and `undefined`.

```typescript
const myNumber: number = 42;
const myString: string = "Hello, TypeScript!";
const isLearning: boolean = true;
const myNullValue: null = null;
const myUndefinedValue: undefined = undefined;
```

Use these types to explicitly specify the data type you are working with. TypeScript helps catch errors by ensuring that variables have the correct type.

## 2. Const vs Let
`const` is used for values that do not change, while `let` is used for values that can change.

```typescript
const pi: number = 3.14;
let counter: number = 0;
counter += 1;
```

- `const` creates a read-only reference, while `let` allows reassignment.

## 3. Functions
You can declare functions with specific type annotations for arguments and return values.

### Function Declarations

```typescript
function add(a: number, b: number): number {
  return a + b;
}

const sum = add(3, 5); // sum is 8
```

Function declarations are useful when you need a named function that might be reused or referenced before it is defined.

### Arrow Functions

Arrow functions are a concise syntax for writing functions.

```typescript
const subtract = (a: number, b: number): number => {
  return a - b;
};

const difference = subtract(10, 3); // difference is 7
```

Arrow functions are often used for inline functions or callbacks due to their shorter syntax, especially in places like array methods (`map`, `filter`, etc.).

## 4. Imports and Exports
You can export variables, functions, or classes from one file to import into another.

```typescript
// mathUtils.ts
export function multiply(a: number, b: number): number {
  return a * b;
}
```

```typescript
// main.ts
import { multiply } from './mathUtils';
let product = multiply(3, 4); // product is 12
```

Use `export` and `import` to split your code into reusable modules.

## 5. Conditional Logic
Conditional statements work similarly to JavaScript, with type safety provided.

```typescript
const age: number = 18;
if (age >= 18) {
  console.log("You are an adult.");
} else {
  console.log("You are a minor.");
}
```

TypeScript helps you write reliable conditional logic by enforcing proper type usage.

### Ternary Operator
The ternary operator is a shorthand for simple conditional expressions.

```typescript
const canVote = age >= 18 ? "Yes, you can vote." : "No, you cannot vote.";
console.log(canVote); // "Yes, you can vote."
```

Use the ternary operator for concise conditional logic when there is a simple true/false condition.

### Boolean Operators
TypeScript supports boolean operators like `&&`, `||`, and `!` for combining conditions.

```typescript
const hasID = true;
const isAdult = age >= 18;

if (hasID && isAdult) {
  console.log("Access granted.");
} else {
  console.log("Access denied.");
}
```

- `&&` (AND) checks if both conditions are true.
- `||` (OR) checks if at least one condition is true.
- `!` (NOT) negates a boolean value.

## 6. Loops
TypeScript supports `for`, `while`, and `for...of` loops.

```typescript
let items: string[] = ["apple", "banana", "cherry"];

// For loop
for (let i = 0; i < items.length; i++) {
  console.log(items[i]);
}

// While loop
let index = 0;
while (index < items.length) {
  console.log(items[index]);
  index++;
}

// For...of loop
for (let item of items) {
  console.log(item);
}
```

Using TypeScript with loops helps prevent errors like trying to access properties that don't exist.

## 7. Arrays
Arrays in TypeScript can be strongly typed.

```typescript
const numbers: number[] = [1, 2, 3, 4, 5];

// Lookup by index, zero-indexed
console.log(numbers[2]); // 3

// Length of array
console.log(numbers.length); // 5

// Map applies a function to every element in the array
// Get the square of each number:
const squaredNumbers = numbers.map(num => num * num); // [1, 4, 9, 16, 25]

// Filter returns an array of elements that meet the given condition
// Get only the even numbers:
const evenNumbers = numbers.filter(num => num % 2 === 0); // [2, 4]

// Find returns the first element that meets the given condition
// Get the first number greater than two:
const firstGreaterThanTwo = numbers.find(num => num > 2); // 3
```

TypeScript enforces consistent types within arrays, preventing mixed types unless explicitly allowed.

## 8. Nullity
You can use `null` and `undefined` to handle missing values.

```typescript
function greet(name: string | null): string {
  if (name === null) {
    return "Hello, stranger!";
  }
  return `Hello, ${name}!`;
}

const message = greet(null); // "Hello, stranger!"
```

TypeScript encourages explicit handling of `null` and `undefined` to prevent unexpected errors.

### Nullish Coalescing (`??`)
The `??` operator returns the right-hand value if the left-hand value is `null` or `undefined`.

```typescript
const input: string | null = null;
const defaultValue = input ?? "Default value";
console.log(defaultValue); // "Default value"
```

The `??` operator is useful for providing default values when a value might be `null` or `undefined`.

## 9. Objects
Define objects with keys and their types. You can use features like conditional chaining and destructuring.

```typescript
type Person = {
  name: string;
  age: number;
  address?: {
    city?: string;
    zipCode?: number;
  };
};

const personWithAddress: Person = {
  name: "Alice",
  age: 30,
  address: {
    city: "Wonderland",
    zipCode: 12345
  }
};

const personWithoutAddress: Person = {
  name: "Bob",
  age: 25
};

// Destructuring
const { name, age } = personWithAddress;
console.log(name, age); // "Alice", 30

// Conditional chaining
const city = personWithAddress.address?.city; // "Wonderland"
const missingCity = personWithoutAddress.address?.city; // undefined
```

Using conditional chaining (`?.`) allows you to safely access nested properties without worrying about `undefined` values, which is especially helpful when dealing with optional or nullable properties.

## 10. Events and Callbacks
Functions can be passed as arguments to handle events or callbacks.

```typescript
function onButtonClick(callback: () => void): void {
  console.log("Button clicked!");
  callback();
}

onButtonClick(() => {
  console.log("Callback executed!");
});
```

TypeScript ensures that the callback has the correct type, avoiding runtime issues.

## 11. Async/Await
Use `async` and `await` for handling asynchronous operations.

```typescript
async function fetchData(): Promise<string> {
  const response = await fetch('https://api.example.com/data');
  const data = await response.json();
  return data.message;
}
```

Async/await allows you to write asynchronous code that looks synchronous, improving readability.

## 12. Promises
Promises represent future values that can be resolved or rejected.

```typescript
function delay(ms: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, ms));
}

delay(1000).then(() => console.log("1 second passed"));
```

TypeScript enforces correct usage of promises, making asynchronous code easier to manage.

## 13. Union and Intersection Types
Union types allow multiple types, while intersection types combine types.

```typescript
// Union type
let result: string | number;
result = "Success";
result = 200;

// Intersection type
type A = { name: string };
type B = { age: number };
const personInfo: A & B = { name: "Alice", age: 30 };
```

Union types (`|`) allow flexibility, while intersection types (`&`) combine multiple types into one.

## 14. Type Narrowing and Guards
Type narrowing lets you refine types within conditional blocks.

```typescript
function printId(id: string | number): void {
  if (typeof id === "string") {
    console.log(`ID is a string: ${id.toUpperCase()}`);
  } else {
    console.log(`ID is a number: ${id}`);
  }
}
```

Type guards like `typeof` help differentiate between types, allowing you to safely access properties or methods.

## 15. Generics
Generics let you write reusable functions or classes that work with any type.

```typescript
function identity<T>(value: T): T {
  return value;
}

let num = identity<number>(42); // 42
let str = identity<string>("Hello"); // "Hello"
```

Generics (`<T>`) provide type safety while keeping your code flexible and reusable.
