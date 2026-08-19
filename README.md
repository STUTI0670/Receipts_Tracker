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
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>
FRONTEND_URL=http://localhost:5173
```

The backend reads the MongoDB URI from `process.env.MONGODB_URI` and will not start without it.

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
