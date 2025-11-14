# Gallery: sculptures page


> The `SculpturesPage` component presents a simple and interactive gallery for browsing a collection of sculptures.

## Features
- Shows information about a single sculpture, including:
  - its name,
  - artist,
  - year
  - image
  - and a short description.
- **Displays** the current position in the gallery and the total number of sculptures, helping you track where you are in the sequence.
- Provides a **“Next”** button to advance through the sculpture list.

**How It Works:** Hook flow
- The component uses React’s `useState` hook to keep track of the gallery’s current index position.
- When the “Next” button is pressed, the index state increases, and the next sculpture’s information is shown to the user.
- All sculpture data is sourced from the `sculptureList` array imported from a data module, making it easy to update or swap out content.

```mermaid
flowchart TD
    A["User clicks 'Next' button"] --> B["handleClick function"]
    B --> C["Calls setIndex(index + 1)"]
    C --> D["React schedules re-render"]
    D --> E["Component Render Phase"]
    E --> F["Reads sculptureList[index]"]
    F --> G["Returns updated UI with new sculpture"]
    G --> H["React updates DOM"]
    H --> I["User sees new sculpture on screen"]

```

## Code

```js
import { useState } from "react";
import { sculptureList } from "./data.js";

export default function SculpturesPage() {
  const [index, setIndex] = useState(0);

  function handleClick() {
    setIndex(index + 1);
  }

  let sculpture = sculptureList[index];
  return (
    <>
      <h2>Sculpures Gallery</h2>
      <button onClick={handleClick}>Next</button>({index + 1} of{" "}
      {sculptureList.length})
      <h2>
        <i>{sculptureList[index].name} </i>
        by {sculptureList[index].artist}
      </h2>
      <p>{sculptureList[index].year}</p>
      <img src={sculpture.url} alt={sculpture.alt} />
      <p>{sculpture.description}</p>
    </>
  );
}

```

