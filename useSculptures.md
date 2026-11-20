# SculpturesContext & useSculptures

- [Sculptures-Data-Flow](https://diagrammersamples.s3.eu-central-1.amazonaws.com/Sculptures-Data-Flow.html)
- [Sculptures-Data-Flow: playground](https://diagrammersamples.s3.eu-central-1.amazonaws.com/Sculptures-Data-Flow_playground.html)

> One file, five pieces. Each piece has one job.

## What each piece does

<img width="887" height="552" alt="image" src="https://github.com/user-attachments/assets/26fd9ef3-0696-4c36-8f2a-b56db6a21884" />

| Piece                 | Type                 | Job                                                                        | Exported?           |
| --------------------- | -------------------- | -------------------------------------------------------------------------- | ------------------- |
| `unwrap`              | function             | Neon returns `{ data, error }`. This turns an error into a normal `throw`. | No (private helper) |
| `SculptureApiService` | object               | The only place that talks to Neon (`getAll`, `create`, `remove`).          | No (private)        |
| `SculpturesContext`   | context              | An empty "shared box" React uses to pass data down the component tree.     | No (private)        |
| `SculpturesProvider`  | function (component) | Holds the state, calls the service, fills the box.                         | **Yes**             |
| `useSculptures`       | function (hook)      | A shortcut for components to read the box.                                 | **Yes**             |

So there are 3 functions, 1 object and 1 context.

## Why only 2 are exported, and why not `default`

Other files only need two things:

- the **provider**, to wrap the app
- the **hook**, to read the data

Everything else is an internal detail. Keeping it private means nobody can use it by accident.

A file can have only one `export default`. This file exports two things, so both are **named exports** and are imported with braces:

```jsx
import { SculpturesProvider, useSculptures } from "./SculpturesContext";
```

## The flow

```
Neon DB
   ↑↓
neon client ── unwrap ── SculptureApiService
                              ↑↓
                      SculpturesProvider  (state: sculptures, loading, error)
                              ↓  context
                        useSculptures()
                              ↓
                  Components (render the list, buttons)
```

### On load

1. `main.jsx` wraps the app in `<SculpturesProvider>`.
2. The provider mounts and `useEffect` runs `SculptureApiService.getAll()`.
3. The service asks Neon, `unwrap` checks for an error, and the rows come back.
4. The provider calls `setSculptures(rows)`, so React re-renders.
5. Any component that called `useSculptures()` now gets the new `sculptures` and draws the list.

### On add or remove

1. A component calls `addSculpture(data)` (or `removeSculpture(id)`) from the hook.
2. The provider runs the service, which sends the insert (or delete) to Neon.
3. Neon confirms, and the provider updates its state (appends the new row, or filters the removed one out).
4. React re-renders, and the list shows the change.

## Why it is split this way

- **Service:** database logic lives in one place. If you change Neon for another API, only the service changes.
- **Provider:** state lives in one place, so all components see the same list.
- **Hook:** components never touch Neon or the context directly. They just ask for `sculptures`, which keeps them simple.

## Using it in a component

```jsx
import { useSculptures } from "./SculpturesContext";

function SculptureList() {
  const { sculptures, loading, error, removeSculpture } = useSculptures();

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return (
    <ul>
      {sculptures.map((s) => (
        <li key={s.id}>
          {s.name}
          <button onClick={() => removeSculpture(s.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```