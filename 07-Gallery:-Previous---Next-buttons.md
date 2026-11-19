# Gallery: Previous / Next buttons

> Code: [SculpturesPage.jsx](https://github.com/AlbertProfe/sculptures/blob/main/sculptures/src/SculpturesPage.jsx)
> Docs: [react.dev: State: A Component's Memory](https://react.dev/learn/state-a-components-memory)

## Summary

<img width="261" height="147" alt="image" src="https://github.com/user-attachments/assets/866ce22f-f98b-4af8-b26d-e5f63226d9b4" />


<img width="1294" height="911" alt="image" src="https://github.com/user-attachments/assets/03464bad-8979-4349-830b-406d5dfc245f" />


- Added a **Previous** button next to **Next**.
- **Next** is **disabled** on the last sculpture, so it can't go past the end of the list (before this, it crashed).
- **Previous** is **disabled** on the first sculpture.
- The counter **(1 of 12)** is now on its **own line**, under the buttons.

## How it works

One piece of state: `index`, the position of the sculpture on screen.

```jsx
const [index, setIndex] = useState(0);

function handleClick() {
  setIndex(index + 1);
}

function handlePrevious() {
  setIndex(index - 1);
}

const isFirst = index === 0;
const isLast = index === sculptureList.length - 1;
```

- `isFirst` and `isLast` are **worked out from `index` on every render**. They don't need their own state.
- `disabled={true}` makes the button unclickable, so `index` always stays between `0` and `length - 1`.

## JSX

```jsx
<button onClick={handlePrevious} disabled={isFirst}>
  Previous
</button>{" "}
<button onClick={handleClick} disabled={isLast}>
  Next
</button>
<p>
  ({index + 1} of {sculptureList.length})
</p>
```

| Part | Why |
|---|---|
| `disabled={isFirst}` | no going below the first sculpture |
| `disabled={isLast}` | no going past the last sculpture |
| `{" "}` | a space between the two buttons |
| `<p>` around the counter | `<p>` is a block element, so it starts a **new line** |
| `index + 1` | `index` starts at `0`, people count from `1` |

## States

| Position | Previous | Next | Counter |
|---|---|---|---|
| first | disabled | enabled | (1 of 12) |
| middle | enabled | enabled | (5 of 12) |
| last | enabled | disabled | (12 of 12) |

## Bug fixed

Before: clicking **Next** on the last sculpture set `index` to `12`. Then `sculptureList[12]` was `undefined`, and reading `.name` crashed the page.
After: **Next** can't be clicked on the last sculpture, so this can't happen.
~~~

The "Bug fixed" section describes what the old code would do: reading `sculptureList[12].name` on an `undefined` item throws an error. I haven't actually run the app to reproduce the crash.