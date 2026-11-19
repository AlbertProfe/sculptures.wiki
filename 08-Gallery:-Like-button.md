# Gallery: Like button

> Code: [SculpturesPage.jsx](https://github.com/AlbertProfe/sculptures/blob/main/sculptures/src/SculpturesPage.jsx)
> Docs: [react.dev: Conditional Rendering](https://react.dev/learn/conditional-rendering) · [react.dev: Updating Objects in State](https://react.dev/learn/updating-objects-in-state)

## Summary

<img width="641" height="334" alt="image" src="https://github.com/user-attachments/assets/886a9305-0499-47a1-8a52-835cdd98fc24" />
<img width="670" height="358" alt="image" src="https://github.com/user-attachments/assets/e97ab3b9-58cf-494c-974c-6310744c40ad" />

- Each sculpture has its own **Like** button, which switches between **Like** and **Unlike**.
- A line below it shows the result: **You like this sculpture** in bold, or "Not liked yet".
- Likes are kept **per sculpture**: if you like one, go Next and come back, it is still liked.

## How it works

One state object, `likes`, keyed by the sculpture's **index** (position in the list):

```jsx
const [likes, setLikes] = useState({});   // e.g. { 0: true, 3: true }

function handleLike() {
  setLikes({ ...likes, [index]: !likes[index] });
}

const isLiked = likes[index] === true;
```

| Part | Why |
|---|---|
| `useState({})` | starts empty: nothing liked |
| `{ ...likes }` | copies the object (never change state directly) |
| `[index]: !likes[index]` | flips only the current sculpture |
| `isLiked` | worked out on each render, doesn't need its own state |

## JSX: conditional text

```jsx
<button onClick={handleLike}>{isLiked ? "Unlike" : "Like"}</button>
<p>{isLiked ? <strong>You like this sculpture</strong> : "Not liked yet"}</p>
```

`condition ? A : B` is the **ternary operator**: it shows `A` if true, `B` if false.

## States

| `likes[index]` | Button | Text |
|---|---|---|
| `undefined` (never clicked) | Like | Not liked yet |
| `true` | Unlike | **You like this sculpture** |
| `false` (clicked twice) | Like | Not liked yet |

## Limits

- **Likes are lost when you leave Home.** The router **removes** [SculpturesPage](cci:1://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/SculpturesPage.jsx:3:0-47:1) when you go to another page, so its state goes with it.
  **Fix:** move `likes` into the shared **useContext** provider (see the *useContext* wiki page).
- **Likes are tied to list positions.** `likes` uses the **index**, not the sculpture. Once **Remove** changes a shared list, the positions move, and a like could jump to a different sculpture.
  **Fix:** add an `id` to each sculpture in `data.js`, and key likes by `id`:
  ```jsx
  setLikes({ ...likes, [sculpture.id]: !likes[sculpture.id] });
  ```