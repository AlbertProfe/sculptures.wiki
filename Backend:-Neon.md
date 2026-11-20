# Guide: read a `sculptures` table from React with the Neon Data API


- [Neon: The backend for apps](https://neon.com/)
- [neon-api-rest **branch**](https://github.com/AlbertProfe/sculptures/tree/neon-api-rest)

<img alt="image"
  width="1051"
  style="max-width: 100%; height: auto;"  src="https://github.com/user-attachments/assets/353dc7c0-0319-40e3-9ce3-0ea426776f7b" />
 
Sandbox setup: Neon Postgres + Data API (REST) + Managed Better Auth with **anonymous access** (no sign-in), consumed from a React (Vite) app with `@neondatabase/neon-js`.
 
> Anonymous access means anyone who has your Data API URL can read what you grant to the `anonymous` role. Only grant `SELECT` on data you are happy to make public.
 
---
 
## 1. Neon project

<img img alt="image"
  width="1051"
  style="max-width: 100%; height: auto;" src="https://github.com/user-attachments/assets/14e6cd07-35f2-4753-9718-3dbcc354fa22" />

 
1. In the Neon Console, create a **new project** (Stack-based Auth projects will not work for this guide).
2. Open **Auth** (Settings → Auth) and click **Enable Neon Auth** (Better Auth).
   - Copy the **Auth Base URL** from the Configuration tab, e.g.
     `https://ep-xxx.neonauth.<region>.aws.neon.tech/neondb/auth`
   - Add `http://localhost:5173` as a **trusted domain**.
3. Open **Data API** and enable it with **Neon Auth** as the authentication option.
   - Copy the **Data API URL**, e.g.: `https://ep-xxx.apirest.<region>.aws.neon.tech/neondb/rest/v1`
     
<img alt="image"
  width="1051"
  style="max-width: 100%; height: auto;" src="https://github.com/user-attachments/assets/a31f1196-9922-4cbb-956c-590728cc4d1b" />
<img img alt="image"
  width="1051"
  style="max-width: 100%; height: auto;" src="https://github.com/user-attachments/assets/4bb5c5e1-efd3-4111-bdde-d559aaedf447" />

<img img alt="image"
  width="1051"
  style="max-width: 100%; height: auto;" src="https://github.com/user-attachments/assets/acaea8ef-430b-4688-88a7-270c6947b330" />


## 2. Create the table (Neon SQL Editor)

<img alt="image"
  width="1051"
  style="max-width: 100%; height: auto;"  src="https://github.com/user-attachments/assets/e3483165-f788-4ca2-add3-c385f8ab21ef" />

 
```sql
CREATE TABLE public.sculptures (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL,
  artist text NOT NULL,
  description text NOT NULL,
  year integer NOT NULL,
  location text,
  url text NOT NULL,
  alt text NOT NULL
);
 
INSERT INTO public.sculptures
  (name, artist, description, year, location, url, alt)
VALUES
  (
    'Homenaje a la Neurocirugía',
    'Marta Colvin Andrade',
    'Although Colvin is predominantly known for abstract themes that allude to pre-Hispanic symbols, this gigantic sculpture, an homage to neurosurgery, is one of her most recognizable public art pieces.',
    2023,
    'Oxford Street, 32, London',
    'https://i.imgur.com/Mx7dA2Y.jpg',
    'A bronze statue of two crossed hands delicately holding a human brain in their fingertips.'
  );
 
-- Let anonymous (no sign-in) requests read the table
GRANT USAGE ON SCHEMA public TO anonymous;
GRANT SELECT ON public.sculptures TO anonymous;
 
-- Only needed if Row Level Security is enabled on the table
ALTER TABLE public.sculptures ENABLE ROW LEVEL SECURITY;
CREATE POLICY "anon read sculptures" ON public.sculptures
  FOR SELECT TO anonymous USING (true);

-- Grant insert, Update, Delete Sculpures to Anonymous
GRANT USAGE ON SCHEMA public TO anonymous;
GRANT SELECT, INSERT, UPDATE, DELETE ON public.sculptures TO anonymous;
GRANT USAGE, SELECT ON SEQUENCE public.sculptures_id_seq TO anonymous;

-- Only if RLS is enabled on the table:
CREATE POLICY "anon insert sculptures" ON public.sculptures FOR INSERT TO anonymous WITH CHECK (true);
CREATE POLICY "anon update sculptures" ON public.sculptures FOR UPDATE TO anonymous USING (true) WITH CHECK (true);
CREATE POLICY "anon delete sculptures" ON public.sculptures FOR DELETE TO anonymous USING (true);
-- (the earlier SELECT policy stays)
```
 
## 3. React app
 
```bash
npm create vite@latest sculptures -- --template react
cd sculptures
npm install @neondatabase/neon-js
```

<img alt="image"
  width="1051"
  style="max-width: 100%; height: auto;"  src="https://github.com/user-attachments/assets/4c4999c9-2e3f-4fa5-bf4c-1ebe94bcc7bd" />
<img alt="image"
  width="1051"
  style="max-width: 100%; height: auto;"  src="https://github.com/user-attachments/assets/2ccd039e-6638-4f80-95b6-f369c268821a" />

 
**`.env`** (project root, next to `package.json`; restart `npm run dev` after editing)
 
```
VITE_NEON_AUTH_URL=https://ep-xxx.neonauth.<region>.aws.neon.tech/neondb/auth
VITE_NEON_DATA_API_URL=https://ep-xxx.apirest.<region>.aws.neon.tech/neondb/rest/v1
```
 
**`src/neon.js`**
 
```js
import { createClient } from "@neondatabase/neon-js";
 
export const neon = createClient({
  auth: {
    url: import.meta.env.VITE_NEON_AUTH_URL,
    allowAnonymous: true, // SDK fetches an anonymous token and sends it on each query
  },
  dataApi: {
    url: import.meta.env.VITE_NEON_DATA_API_URL,
  },
});
```
 
**`src/NeonRestList.jsx`**
 
```jsx
import { useEffect, useState } from "react";
import { neon } from "./neon";
 
export default function NeonRestList({ table = "sculptures" }) {
  const [rows, setRows] = useState([]);
  const [error, setError] = useState(null);
 
  useEffect(() => {
    neon
      .from(table)
      .select("*")
      .limit(20)
      .then(({ data, error }) => {
        if (error) setError(error.message);
        else setRows(data);
      });
  }, [table]);
 
  if (error) return <p style={{ color: "crimson" }}>Error: {error}</p>;
  return (
    <ul>
      {rows.map((r) => (
        <li key={r.id}>
          {r.title} - {r.artist} ({r.year})
        </li>
      ))}
    </ul>
  );
}
```
 
**`src/App.jsx`**
 
```jsx
import NeonRestList from "./NeonRestList";
 
export default function App() {
  return (
    <>
      <h1>Sculptures</h1>
      <NeonRestList table="sculptures" />
    </>
  );
}
```
 
Run `npm run dev` and open http://localhost:5173.
 
## 4. Troubleshooting
 
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| CORS error on `/get-session` | `VITE_NEON_AUTH_URL` points at the database host, or the origin is not trusted | Use the `neonauth` Auth Base URL; add `http://localhost:5173` as a trusted domain |
| `AuthRequiredError` | No token | Set `allowAnonymous: true` in `neon.js` |
| 404 on `/rest/v1/<table>` | Table name wrong or table not created yet | Check the name; wait a minute for the schema cache |
| `permission denied for table` | `anonymous` role lacks privileges | Run the `GRANT USAGE` / `GRANT SELECT` statements |
| 200 with `[]` | RLS filters everything, or empty table | Add the `FOR SELECT TO anonymous` policy; check the data |
| Import resolve error | Package or file missing | `npm install @neondatabase/neon-js`; check `src/neon.js` exists |
 
## 5. Next steps
 
- Writes: `neon.from("sculptures").insert({...})` (needs `GRANT INSERT` plus an RLS policy).
- Add real sign-in later with Better Auth and switch the policies from `anonymous` to `authenticated`.
- Generate TypeScript types: `npx @neondatabase/neon-js gen-types --db-url "..."`.
Docs: https://neon.com/docs/data-api/get-started and https://neon.com/docs/reference/javascript-sdk
 