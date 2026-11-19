# React Router: navigation with links

> Code: [sculptures/src](https://github.com/AlbertProfe/sculptures/tree/main/sculptures/src)
> Tutorial: [albertprofe wiki: React JS App: router](https://albertprofe.dev/reactjs/reactjs-app-router.html)
> Docs: [reactrouter.com](https://reactrouter.com/)
> Ref: [React JS App: router](https://albertprofe.dev/reactjs/reactjs-app-router.html)

## Summary

<img width="1415" height="854" alt="image" src="https://github.com/user-attachments/assets/9d00934b-0af1-480a-ac66-beb12d854d25" />



- **Before**: [App.jsx](cci:7://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/App.jsx:0:0-0:0) used `useState("sculpture-page")`, a `switch`, and `<button onClick>` to choose which page to draw.
- **After**: **React Router** chooses the page from the **URL**. The menu uses `<Link>`, not buttons.
- The browser's **Back / Forward** buttons work, and every page has its **own URL** you can bookmark or share.

## Install

```bash
npm i react-router-dom
```

> It's a normal **dependency**, not `-D`: the router runs in the browser.

## Routes

| URL | Component |
|---|---|
| `/` | `SculpturesPage` |
| `/add` | `SculpturesAdd` |
| `/remove` | `SculpturesRemove` |
| `/filter-by-year` | `SculpturesFilteredByYear` |
| anything else (`*`) | "Select a page" |

## Files

### [App.jsx](cci:7://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/App.jsx:0:0-0:0): the route map

```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<SculpturesPage />} />
          <Route path="add" element={<SculptureAdd />} />
          <Route path="remove" element={<SculptureRemove />} />
          <Route path="filter-by-year" element={<SculpturesFilteredByYear />} />
          <Route path="*" element={<div>Select a page</div>} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

### [Layout.jsx](cci:7://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/Layout.jsx:0:0-0:0): shared title + menu

```jsx
import { Outlet, Link } from "react-router-dom";

export default function Layout() {
  return (
    <>
      <h1>Sculptures Site </h1>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/add">Add</Link>
        <Link to="/remove">Remove</Link>
        <Link to="/filter-by-year">Filter by year</Link>
      </nav>
      <Outlet />
    </>
  );
}
```

## Key words

| Word | What it does |
|---|---|
| `BrowserRouter` | connects React to the browser URL and history |
| `Routes` | looks at the URL and picks the **one** matching `Route` |
| `Route` | `path` + `element`: "for this URL, draw this component" |
| `index` | the child route for the parent path itself (`/`) |
| `path="*"` | catches any URL that doesn't match (like a 404 page) |
| [Layout](cci:1://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/Layout.jsx:2:0-17:1) | parent route: shared content (title, menu) on every page |
| `<Outlet />` | where the matching child page is drawn inside [Layout](cci:1://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/Layout.jsx:2:0-17:1) |
| `<Link to>` | changes the URL **without reloading** the page. Use it for internal links, not `<a href>` |

## Flow

```text
click <Link to="/add">
   -> URL becomes /add (no reload)
   -> <Routes> matches path="add"
   -> <Layout> stays, <Outlet /> draws <SculptureAdd />
```

## Styling

The menu is a `<nav>`, styled in [index.css](cci:7://file:///home/albert/MyProjects/ReactProject/sculptures/sculptures/src/index.css:0:0-0:0) with the `nav` **element selector** (no classes, no inline styles):

```css
nav {
  display: flex;
  gap: 1rem;
  border-bottom: 2px solid #ccc;
  padding-bottom: 0.5rem;
  margin-bottom: 2rem;
}
```

## Known limit / next step

Each page still has **its own copy** of `sculptureList` (`useState(sculptureList)`). A sculpture you add on `/add` is gone when you go to `/remove`.
**Next:** a shared list with `useContext` (see the *useContext* wiki page).