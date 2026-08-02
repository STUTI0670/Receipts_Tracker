# Receipt Tracker

A lightweight full-stack app for managing personal or business receipts. Users can add, search, filter, edit, and delete receipt records, including an image preview for each item.

## Features

- Add new receipts with store name, amount, category, and optional image
- View all saved receipts in a clean dashboard
- Search by store name
- Filter by category
- Edit existing entries
- Delete records
- Toggle between light and dark mode
- Store receipt data in MongoDB
- Upload receipt images as base64 data URLs

## Tech Stack

- Frontend: React + Vite
- Backend: Node.js + Express
- Database: MongoDB with Mongoose
- HTTP client: Axios
- Styling: custom CSS and React components

## Project Structure

```text
Receipts Tracker/
├── crud-backend/
│   ├── server.js
│   ├── package.json
│   └── README.md
├── my-react-app/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
├── README.md
└── package.json
```

## Prerequisites

Before starting, make sure you have:

- Node.js 18+
- npm
- A MongoDB Atlas account or local MongoDB instance

## Setup

### 1) Install backend dependencies

```bash
cd crud-backend
npm install
```

### 2) Install frontend dependencies

```bash
cd ../my-react-app
npm install
```

### 3) Configure environment variables

Create a `.env` file inside `crud-backend/`:

```env
PORT=5000
MONGODB_URI=mongodb+srv://your-user:your-password@your-cluster.mongodb.net/your-database
FRONTEND_URL=http://localhost:5173
```

If you do not use environment variables, the backend will fall back to the default MongoDB URI already defined in `server.js`.

## Run the app

### Start the backend

```bash
cd crud-backend
node server.js
```

The API will run on:

```text
http://localhost:5000
```

### Start the frontend

```bash
cd my-react-app
npm run dev -- --host 0.0.0.0
```

The app will be available at:

```text
http://localhost:5173
```

## API Endpoints

### GET /items
Returns all receipt records.

### POST /items
Creates a new receipt record.

### PUT /items/:id
Updates an existing receipt record.

### DELETE /items/:id
Deletes a receipt record.

## Data Model

Each receipt record contains:

```json
{
  "store": "Walmart",
  "amount": "42.75",
  "category": "Groceries",
  "image": "data:image/jpeg;base64,..."
}
```

## Usage

1. Open the frontend in the browser.
2. Enter a store name, amount, and category.
3. Optionally add a receipt image.
4. Click Add to save the receipt.
5. Use search and category filters to find records quickly.
6. Edit or remove entries as needed.

## Notes

- The backend allows large JSON payloads up to 10 MB so image uploads can be stored safely.
- CORS is enabled for the frontend development origin.
- The project is designed as a simple full-stack CRUD app and is easy to extend.

## License

This project is for learning and personal use.

## Contributing

Feel free to fork the project, improve the UI, add validation, or extend the backend features.


### Data Flow — Editing a Receipt

1. User clicks pencil icon → `edit(item)` runs → fills form with existing data →
   stores `item._id` in `editId`
2. Form inputs now show current values. Button changes from "+ Add" to "✓ Update".
   Blue "Editing" badge appears.
3. User changes values → `onChange` updates `form` state as usual
4. User clicks **Update** → `submit()` sees `editId` is not null →
   `axios.put(`${API}/${editId}`, form)` → Express calls `findByIdAndUpdate`
5. MongoDB overwrites the fields → `fetchItems()` reloads → updated row shows in table

---

### Data Flow — Deleting a Receipt

1. User clicks trash icon → `remove(item._id)` runs
2. `axios.delete(`${API}/${id}`)` → Express calls `findByIdAndDelete`
3. MongoDB removes the document → `fetchItems()` reloads
4. React re-renders — the row plays an exit animation (fades + collapses) before disappearing

---

### Data Flow — Searching and Filtering

No server request needed — all happens in the browser:

```js
const rows = items.filter(
  (i) =>
    (i.store || "").toLowerCase().includes(search.toLowerCase()) &&
    (i.category || "").toLowerCase().includes(filterCat.toLowerCase())
);
```

`items` always holds the full list. `rows` is a filtered copy recalculated on every render.
As the user types, React re-renders, `rows` updates, and the table shows only matching receipts.
Real-time with zero network requests.

---

### Dark Mode — Pure CSS

```jsx
<div className={`shell ${isDark ? "dark" : ""}`}>
```

When `isDark` is true, the div gets the class `dark`. The CSS defines two sets of
colour variables — one under `:root` (light) and one under `.dark`.
Adding that class swaps all variables at once. Every element uses `var(--bg)`
or `var(--text)` so they all update automatically.

**Analogy:** All lights in the house wired to one master switch. Flip it — everything changes.

---

### The StyleInjector Pattern

```js
function StyleInjector() {
  useEffect(() => {
    const el = document.createElement("style");
    el.textContent = css;
    document.head.appendChild(el);
    return () => document.head.removeChild(el);
  }, []);
  return null;
}
```

This invisible component's only job is to insert the CSS string into the page's `<head>`
so the browser reads it as a stylesheet. `return null` means it renders nothing visible.
The cleanup function removes the style tag if the component ever unmounts.

---

### CSS Grid — The Table Columns

```css
grid-template-columns: 40px 2fr 80px 2fr 88px;
```

Five columns: image (40px fixed), store (flexible), amount (80px fixed),
category (flexible), actions (88px fixed).
The header row and every data row use the exact same definition —
that is why data lines up perfectly under the headings.

---

## Key Terms Cheat Sheet

| Concept         | One-Line Explanation                            | Analogy                                     |
|-----------------|-------------------------------------------------|---------------------------------------------|
| useState        | Stores data that can change                     | A sticky note you can rewrite               |
| useEffect       | Runs code once after the component appears      | An alarm set for when you arrive at work    |
| async/await     | Wait for slow operations without freezing       | Chef puts dish in oven, preps other food    |
| axios.get       | Fetch data from server                          | Calling the kitchen to ask what is available|
| axios.post      | Send new data to server to be stored            | Placing a new order                         |
| axios.put       | Update existing data on the server              | Calling to change your order                |
| axios.delete    | Remove data from the server                     | Cancelling your order                       |
| ...spread       | Copy all properties of an object                | Photocopying a form and changing one field  |
| .filter()       | Keep only items that pass a test                | A bouncer who checks everyone at the door   |
| .map()          | Transform every item in an array                | Assembly line worker modifying each product |
| base64          | Image file converted to a plain text string     | Describing a painting in words              |
| CSS variables   | Named colour values reused everywhere           | A paint swatch referenced across a blueprint|
| Controlled input| Input always shows exactly what is in state     | A screen showing only what the computer says|
| Middleware      | Code that runs on every request before routes   | Security checkpoint at the building entrance|
| Schema          | Blueprint for what a database document must have| A form template every receipt must fill in  |
| Route parameter | Placeholder in a URL like /items/:id            | A blank in a sentence you fill in later     |
| Promise.all     | Run multiple async operations in parallel       | Several chefs cooking different dishes at once|

---

## How to Run the App

**Terminal 1 — Start the backend:**
```bash
cd "c:\Users\stuti\Desktop\jfd\Dev\HP\New folder\crud-backend"
node server.js
```
Should print: `Server running` and `MongoDB Connected`

**Terminal 2 — Start the frontend:**
```bash
cd "c:\Users\stuti\Desktop\jfd\Dev\HP\New folder\my-react-app"
npm run dev
```

Then open `http://localhost:5173` in your browser.
Both terminals must stay running at the same time.
