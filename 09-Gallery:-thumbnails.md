# Gallery: Thumbnails

> Code: [SculpturesPage.jsx](https://github.com/AlbertProfe/sculptures/blob/main/sculptures/src/SculpturesPage.jsx)
> Docs: [react.dev: Conditional Rendering](https://react.dev/learn/conditional-rendering) · [react.dev: Updating Objects in State](https://react.dev/learn/updating-objects-in-state)

## Summary

<img width="957" height="619" alt="image" src="https://github.com/user-attachments/assets/8c8f9e4d-204c-4cc7-a38f-8be18ead255e" />

The gallery now has a row of small thumbnails for all 12 sculptures, and clicking one jumps to it. 

SculpturesPage.jsx (SculpturesPage.jsx:37-48):

## How it works

The row: below the "(1 of 12)" counter, each sculpture becomes a <button> with its image inside.
Click: each button calls setIndex(i), so the main view jumps to that sculpture. Previous/Next stay in sync because they use the same index.
Current thumbnail: it gets aria-current="true", which is also what the CSS uses to highlight it.
Hover: title shows the sculpture's name.

## Limits

index.css (index.css:53-62), still with no classes:

button img: a descendant selector. It only matches images inside buttons, which are just the thumbnails, and makes them 60×60 with object-fit: cover so they aren't stretched. The big main image isn't affected.
button[aria-current="true"]: an attribute selector. It puts an outline around the current thumbnail in the heading color, so it works in light and dark mode.
All 12 images now load when Home opens, not just the one on screen. The images are linked at full size and the browser only shrinks them for display, so each thumbnail downloads the full image.



