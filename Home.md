Welcome to the sculptures wiki!

# React: Summary of Hooks and State Management

React's state management enables interactive user interfaces by providing components with their own persistent, updatable data. The `useState` hook is the primary tool for this in function components.

---

### useState Hook

- `useState` lets a function component store a value and re-render whenever it changes[web:13][web:17].
- It returns an array with two elements:
  - The current value of state.
  - A function to update that value and trigger a re-render[web:15][web:13].

**Example:**
const [page, setPage] = useState("sculpture-page");

- Whenever `setPage` changes the value, the component re-renders with the new state[web:13][web:17].

---

### State Management in Component Structure

Your app example maintains current page selection by storing the page key in React state, then rendering a page-specific component according to its value.

- Button clicks call `setCurrentPage` with a new value, triggering a re-render that shows the chosen child component.
- Central state management in the parent ensures coordinated navigation and UI updates[web:17][web:18].

---

### Props

- Props allow data to flow from parent to child components.
- Parent components can pass functions as props for child-to-parent communication, e.g., adding or removing items, updating parent state[web:17].

---

### Conditional Rendering

- Components can selectively render children or UI fragments based on current state values[web:17].
- In your app, the dispatcher uses a switch on `currentPage` to choose which component is visible.

---

### Quick Summary Table

| Concept              | Description                                                | Example                             |
|----------------------|-----------------------------------------------------------|-------------------------------------|
| useState             | Stores a state variable and its updater                   | `useState("sculpture-page")`        |
| setState function    | Updates state, triggers a UI re-render                    | `setCurrentPage("add")`             |
| Props                | Passes data or functions down to child components         | `<SculpturesPage />`                |
| Conditional Render   | Renders different UI based on the state                   | `dispatcherPage()` function         |

---

### Example Patterns

- Multiple state hooks can track different values (e.g., selected sculpture and form dialogs)[web:13].
- State can be initialized from props—use `useEffect` if you want to update state when props change[web:12][web:14].
- For complex UI, lift shared state to a common parent or use React Context[web:13][web:18].

---



