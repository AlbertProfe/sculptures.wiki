# CSS: Minimum CSS

> Full guide: [docs/css/README.md](https://github.com/AlbertProfe/sculptures/blob/main/docs/css/README.md)
> Source: [sculptures/src/index.css](https://github.com/AlbertProfe/sculptures/blob/main/sculptures/src/index.css)
> Learn more: [W3Schools CSS Tutorial](https://www.w3schools.com/css/)

## Summary

- **One CSS file** (`index.css`, ~50 lines), loaded once in `main.jsx` with `import './index.css'`.
- **No classes, no frameworks**: we only style **HTML tags** and the `#root` box.
- **Light / dark mode** for free, using 3 CSS variables.
- Everything **centered**, modern **font**, softer **colors**.

| No CSS | With our CSS |
|---|---|
| ![Home without CSS](https://raw.githubusercontent.com/AlbertProfe/sculptures/main/docs/css/img/home-no-css.png) | ![Home with CSS](https://raw.githubusercontent.com/AlbertProfe/sculptures/main/docs/css/img/home.png) |

## Five words

| Word | Looks like | Selects / does | W3Schools |
|---|---|---|---|
| **Rule** | `h1 { color: red; }` | selector + property + value | [Syntax](https://www.w3schools.com/css/css_syntax.asp) |
| **Element selector** | `ul`, `h1`, `table` | all elements of that tag | [Selectors](https://www.w3schools.com/css/css_selectors.asp) |
| **Id selector** | `#root` | the one element with that `id` | [#id](https://www.w3schools.com/cssref/sel_id.php) |
| **Pseudo-class** | `:root`, `:hover` | elements by state or position | [Pseudo-classes](https://www.w3schools.com/css/css_pseudo_classes.asp) |
| **At-rule** | `@media` | **when** other rules apply (not a selector) | [At-rules](https://www.w3schools.com/cssref/css_ref_atrules.php) |

## The rules

| # | Selector | What it does |
|---|---|---|
| 1 | `:root` | color **variables** (`--text`, `--text-h`, `--bg`), font `18px system-ui`, light/dark support |
| 2 | `@media (prefers-color-scheme: dark)` | dark mode: only **changes the 3 variables** |
| 3 | `body` | `margin: 0` removes the browser's default 8px margin |
| 4 | `#root` | the React box: max **1126px** wide, **centered**, text centered |
| 5 | `h1`, `h2` | darker color, weight 500, responsive `h1` size with `clamp()` |
| 6 | `table` | `margin: 0 auto` centers the table box |
| 7 | `ul` | no bullets, no left padding |

## `:root` vs `#root`

| | `:root` | `#root` |
|---|---|---|
| Type | pseudo-class (`:`) | id selector (`#`) |
| Selects | `<html>` (top of the page) | `<div id="root">` in `index.html` |
| Used for | variables, font, colors | the box where React draws the app |

```text
<html>              <- :root
  <body>            <- body
    <div id="root"> <- #root  (React app lives here)
```

## Light / dark

| Light | Dark |
|---|---|
| ![Light](https://raw.githubusercontent.com/AlbertProfe/sculptures/main/docs/css/img/home.png) | ![Dark](https://raw.githubusercontent.com/AlbertProfe/sculptures/main/docs/css/img/home-dark.png) |

## What we did **not** need

- No CSS classes (`className`)
- No CSS framework (Bootstrap, Tailwind...)
- No `App.css` (Vite template file, deleted)
