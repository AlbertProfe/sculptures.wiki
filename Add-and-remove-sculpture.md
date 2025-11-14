# Updating a immutable object

- [Updating Objects in State](https://react.dev/learn/updating-objects-in-state)

## How It Works

```js
setPerson({
  ...person,
  lastName: e.target.value
});
```

The `useState` hook stores an object (`person`) representing the state.

The `spread` operator (`...person`) creates a shallow copy of the current person object and places its properties in a new object.

The next line, `lastName: e.target.value`, **overwrites** just the `lastName` property in that new object with the latest form input value.

This new object is then passed to `setPerson`, so _React’s state is updated with a fresh object reference_, ensuring React properly detects changes and triggers a re-render.​

> **Immutability**: This approach avoids modifying the original object in state, preserving past state values and preventing bugs that come from direct mutations, which React cannot **track** efficiently.​

### Why Not Mutate Directly?

If we did:

```js
person.lastName = e.target.value; 
setPerson(person);
```

React might not re-render as expected, since the object reference hasn’t changed. Immutability ensures state updates are traceable and reliable, which is critical for React's rendering engine.​

### What is the mechanism for `lastName: e.target.value`?
It overwrites just the lastName property in that new object with the latest form input value.

The mechanism behind the line

```js
lastName: e.target.value
```

in the context of

```js
setPerson({
  ...person,
  lastName: e.target.value
});
```

is due to how `JavaScript` _object literals_ handle property assignment and **overwriting**.

#### Explanation

1. **Spread Operator Creates a Shallow Copy:**
  - The `...person` syntax extracts all enumerable own properties from the existing `person` object and copies them into a new object.
  - This means the new object initially has all the same properties and values as `person`.
  - A shallow copy creates a new object copying only the first-level properties:
    - Nested objects inside still reference the original data, not duplicated.
2. **Property Overwriting in Object Literals:**
  - In JavaScript, when defining an object literal, if the same property key appears multiple times, **the last occurrence takes precedence** and overwrites any previous ones.
  - In this case, the property `lastName` appears inside the spread (`...person`) and again explicitly as `lastName: e.target.value`.
3. **Resulting Object:**
  - The newly created object will contain all properties from `person`.
  - Then, the `lastName` property is set to the value of `e.target.value`, overwriting the original value from the spread.
  - This effectively creates a new object with just the `lastName` property changed.
4. **Why Order Matters:**
  - Placing spread first and the property last ensures the property overwrites the copied value.
  - Reversing the order would cause the overwrite to be discarded because the later spread would overwrite your changes.



> This pattern immutably updates an object by cloning it and replacing just the desired property (`lastName`) with a new value in one concise expression. It leverages JavaScript's behavior where later properties in object literals overwrite earlier ones.


# Updating a immutable Array

- [Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)


## How It Works

```js
setArtists([
  ...artists,
  { id: nextId++, name: name }
]);
```

It works as follows:

- `artists` is an array stored in React state using `useState`.
- The spread operator (`...artists`) creates a shallow copy of the existing array.
- A new object representing an artist `{ id: nextId++, name: name }` is appended to this copied array.
- `setArtists` then replaces the old state with this new array.
- This pattern avoids mutating the original array directly, preserving React's state immutability principle.
- By creating a new array with the added item, React detects the state change and triggers the component to re-render with the updated list.

This is the standard immutable approach to adding an item to an array state in React.


# Add a sculpture


# Remove a sculpture
