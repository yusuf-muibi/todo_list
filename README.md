# To-Do List

A full stack task manager. Create, view, update and delete tasks, with each task stored in MongoDB.

## Stack

- **Frontend:** React 18, Vite, Tailwind CSS, Axios
- **Backend:** Node.js, Express, Mongoose
- **Database:** MongoDB

## API

| Method | Route | Purpose |
| :--- | :--- | :--- |
| GET | /tasks | List all tasks |
| POST | /tasks | List all tasks (used by the frontend on load) |
| POST | /newTask | Create a task (title, description, status) |
| PUT | /tasks/:id | Update a task |
| DELETE | /tasks/:id | Delete a task |

## Run locally

Backend:

```bash
cd backend
npm install
cp .env.example .env    # set MONGO_URL to your MongoDB connection string
npm run dev
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

The frontend currently calls the hosted backend URL in `frontend/src/App.jsx`. Change it to `http://localhost:5000` to use your local backend.

## Contact

Yusuf Muibi: muibiyusuf01@gmail.com, muibiyusuf@hotmail.com
