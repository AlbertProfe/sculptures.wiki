# useContext: one shared sculptures list

> Code: [sculptures/src](https://github.com/AlbertProfe/sculptures/tree/main/sculptures/src)
> Learn more: [react.dev: useContext](https://react.dev/reference/react/useContext) · [react.dev: Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)

Ref: [useContext](https://albertprofe.dev/reactjs/reactjs-hook-context.html)

## Feature

**All components work with the same array of literal objects.**

1. When the app starts, the **context loads** the array from `data.js` **once**.
2. After that, the context's **state** is the app's memory. Add, Remove, Filter and Home all read and change **the same list**.
3. No backend yet: a page refresh resets the list to `data.js`.

## Problem today

Each component imports `sculptureList` and makes **its own copy** with `useState`:

| Component | Today |
|---|---|
| `SculpturesPage` | reads `sculptureList` directly |
| `SculpturesAdd` | `useState(sculptureList)`: adds go into **its own** copy |
| `SculpturesRemove` | `useState(sculptureList)`: removes from **its own** copy |
| `SculpturesFilteredByYear` | filters the original `sculptureList` |

So when you add a sculpture and then go to **Remove**, it isn't there. [App.jsx](cci:7://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/App.jsx:0:0-0:0) unmounts each page when you switch, so every local copy is lost.

## Target

```text
data.js ──(initial value)──> SculpturesProvider (useState)
                                   │
              ┌───────────┬────────┴───────┬──────────────────┐
         SculpturesPage  SculpturesAdd  SculpturesRemove  SculpturesFilteredByYear
            (read)         (add)          (remove)            (read + filter)
```

## Plan

### 1. Create the context: `src/SculpturesContext.jsx`

```jsx
import { createContext, useContext, useState } from "react";
import { sculptureList } from "./data.js";

const SculpturesContext = createContext(null);

export function SculpturesProvider({ children }) {
  const [sculptures, setSculptures] = useState(sculptureList);

  function addSculpture(sculpture) {
    setSculptures([...sculptures, sculpture]);
  }

  function removeSculpture(indexToRemove) {
    setSculptures(sculptures.filter((_, index) => index !== indexToRemove));
  }

  return (
    <SculpturesContext.Provider value={{ sculptures, addSculpture, removeSculpture }}>
      {children}
    </SculpturesContext.Provider>
  );
}

export function useSculptures() {
  return useContext(SculpturesContext);
}
```

### 2. Wrap the app: [App.jsx](cci:7://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/App.jsx:0:0-0:0)

Put `<SculpturesProvider>` around the `<nav>` and `{dispatcherPage()}`. The provider stays mounted when you switch pages, so the list is kept.

### 3. Use it in each component

Replace `import { sculptureList } from "./data.js"` and the local `useState(sculptureList)` with:

```jsx
const { sculptures, addSculpture, removeSculpture } = useSculptures();
```

| Component | Change |
|---|---|
| `SculpturesPage` | use `sculptures` instead of `sculptureList` |
| `SculpturesAdd` | `handleSubmit` calls `addSculpture(sculpture)` |
| `SculpturesRemove` | button calls `removeSculpture(index)` |
| `SculpturesFilteredByYear` | keep only `year` in local state. Work out the list: `sculptures.filter(s => String(s.year) === year)` |

### 4. Check it

- [ ] Add a sculpture, then go to **Remove**: it is listed
- [ ] Remove one, then go to **Home**: the count went down
- [ ] Add one with year 2030, then go to **Filter**, type `2030`: it shows up
- [ ] Refresh the page: back to the 12 sculptures from `data.js`

## Watch out

- **Home `Next` button**: `index` can go past the end of the list (it already can today). After removals that's easier to hit. Use `(index + 1) % sculptures.length`, and handle an empty list.
- **Keys**: lists use `key={index}`. That's fine for now; later, add an `id` to each object in `data.js`.
- **Filter**: don't keep a copy of the filtered list in `useState`. Work it out from `sculptures` on each render, so it is never out of date.

## Rules kept

- `data.js` is **only the starting value**. Nobody changes it.
- **One** state for the list, inside the provider.
- Components keep **only their own form/UI state** (`year`, the new `sculpture` form, `index`).