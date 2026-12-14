JustNote 📝

A full-stack note-taking application with AI-powered note generation.

JustNote is a web-based note-taking application built to make organizing ideas, managing notes, and structuring learning materials easier. It combines a React frontend with a Node.js and Express backend, MongoDB for persistent storage, and Groq AI for generating structured note content.

🌐 Live Demo: https://justnote-azure.vercel.app/

📦 Repository: https://github.com/Arjun2066/DEV-PROJECTS/tree/main/NOTESAPP

---

✨ Features

- User Authentication – User registration and login with password hashing and JWT-based authentication.
- Note Management – Create, view, edit, and delete personal notes.
- Organized Notes – Add tags and assign priority levels (A, B, C) to notes.
- Search & Filtering – Find notes using search and priority filters.
- AI-Powered Note Generation – Generate structured note content using Groq AI.
- Markdown Rendering – Render formatted AI-generated content.
- Responsive Interface – A clean interface designed for managing notes across different screen sizes.
- Protected Routes – Restrict access to authenticated user areas.
- API Rate Limiting – Apply request limits to help protect backend endpoints.

---

🛠️ Tech Stack

Frontend

Technology| Purpose
React 19| UI development
Vite| Development server and build tool
Tailwind CSS| Styling
React Router| Client-side routing
Axios| API communication
React Icons| UI icons
Lottie React| Animations
React Markdown| Markdown rendering

Backend

Technology| Purpose
Node.js| JavaScript runtime
Express 5| REST API
MongoDB| Database
Mongoose| Database modeling
JWT| Authentication
bcryptjs| Password hashing
Groq SDK| AI content generation
express-rate-limit| API rate limiting
dotenv| Environment configuration

---

🏗️ Project Structure

NOTESAPP/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   ├── auth.controllers.js
│   │   ├── note.controllers.js
│   │   └── ai.controllers.js
│   │
│   ├── middleware/
│   │   ├── auth.middleware.js
│   │   └── limit.middleware.js
│   │
│   ├── models/
│   │   ├── user.models.js
│   │   └── note.models.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── note.routes.js
│   │   └── ai.routes.js
│   │
│   ├── utils/
│   │   └── generateToken.utils.js
│   │
│   ├── index.js
│   └── package.json
│
├── frontend/
│   └── notesapp/
│       ├── src/
│       │   ├── api/
│       │   ├── components/
│       │   ├── pages/
│       │   ├── assets/
│       │   ├── App.jsx
│       │   └── main.jsx
│       │
│       └── package.json
│
└── README.md

---

🚀 Getting Started

Follow these steps to run JustNote locally.

Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB database (local or MongoDB Atlas)
- Groq API key

1. Clone the Repository

git clone https://github.com/Arjun2066/DEV-PROJECTS.git
cd DEV-PROJECTS/NOTESAPP

2. Set Up the Backend

cd backend
npm install

Create a ".env" file inside the "backend" directory:

PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
API_KEY=your_groq_api_key

Replace the placeholder values with your own credentials.

Start the backend:

npm run dev

The backend runs on port "8000" by default in the current configuration.

3. Set Up the Frontend

Open another terminal:

cd frontend/notesapp
npm install
npm run dev

Vite will provide a local development URL, usually:

http://localhost:5173

Note: The current frontend Axios configuration points to the deployed Render backend. For local development, update the API base URL in "src/api/axios.js" to your local backend address:

baseURL: "http://localhost:8000/notes"

---

🔌 API Overview

The backend exposes the following REST API routes.

Authentication

Method| Endpoint| Description
POST| "/notes/auth/signup"| Register a user
POST| "/notes/auth/login"| Authenticate a user
GET| "/notes/auth/profile"| Retrieve authenticated user profile

Notes

Method| Endpoint| Description
POST| "/notes/create"| Create a note
GET| "/notes/getmynote"| Retrieve user's notes
PUT| "/notes/:id"| Update a note
DELETE| "/notes/:id"| Delete a note
PATCH| "/notes/:id/pin"| Toggle note pin status
GET| "/notes/search"| Search notes

AI

Method| Endpoint| Description
POST| "/notes/ai/generate"| Generate structured note content

---

🤖 AI Integration

JustNote integrates Groq AI to generate structured learning content.

The generation process uses:

- Note title
- Associated tags
- Selected priority level

The backend sends these inputs to the Groq API using the "llama-3.1-8b-instant" model and returns the generated content to the frontend.

This helps turn a simple topic or idea into structured material that can be saved and organized as a note.

---

🔮 Future Improvements

Some areas planned for further development:

- Stronger API validation and security.
- Automated backend and frontend testing.
- Improved error handling and loading states.
- Enhanced note organization and management.
- Better API documentation.
- Improved deployment and CI/CD workflows.

---

👨‍💻 Author

Arjun Verma

- GitHub: "@Arjun2066" (https://github.com/Arjun2066)
- Project: "JustNote" (https://justnote-azure.vercel.app/)

---

Built as a hands-on full-stack development project to explore frontend engineering, REST APIs, database integration, authentication, and AI-powered application features.
