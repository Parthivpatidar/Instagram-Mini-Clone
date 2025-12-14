
# Instaclone

Instaclone is a MERN-stack social media clone with real-time messaging, image uploads (Cloudinary), JWT authentication, and a responsive React + Tailwind frontend. The project combines a Node/Express + MongoDB backend with a Vite + React frontend and Socket.IO for realtime chat.

**Status:** Working codebase (development-ready). See sections below for setup and deployment.

**Tech stack**
- Frontend: React (Vite), Tailwind CSS, Redux (slices), Vite dev server
- Backend: Node.js, Express, MongoDB (Mongoose), JWT authentication
- Real-time: Socket.IO
- File uploads: Multer + Cloudinary
- Utilities: dotenv, bcryptjs, sharp, cookie-parser, cors

**Key features**
- User authentication (signup / login) with JWT
- Create, edit, delete posts with image uploads
- Likes, comments, and follow/suggestions system
- User profile editing and avatar uploads
- Real-time one-to-one chat using Socket.IO
- Protected routes on frontend, Redux for state management

**Repository layout**
- `backend/` — Express server, controllers, models, routes, socket logic
	- `backend/index.js` — server entrypoint
	- `backend/controllers/` — request handlers (`user.controller.js`, `post.controller.js`, `message.controller.js`)
	- `backend/routes/` — route definitions (`user.route.js`, `post.route.js`, `message.route.js`)
	- `backend/models/` — Mongoose models (`user.model.js`, `post.model.js`, `comment.model.js`, `conversation.model.js`, `message.model.js`)
	- `backend/middlewares/` — middleware utilities (`isAuthenticated.js`, `multer.js`)
	- `backend/socket/socket.js` — Socket.IO setup for realtime messaging
	- `backend/utils/` — helpers for Cloudinary, DataURI, DB connection (`cloudinary.js`, `datauri.js`, `db.js`)

- `frontend/` — Vite + React application with Tailwind
	- `frontend/src/` — React source files
	- `frontend/src/components/` — UI and pages (Feed, Profile, Chat, Login, Signup, etc.)
	- `frontend/src/hooks/` — custom hooks for API usage and RTM
	- `frontend/src/redux/` — Redux slices (`authSlice.js`, `postSlice.js`, `chatSlice.js`, `socketSlice.js`, `store.js`)

- Project root
	- `package.json` — root scripts & backend dependencies
	- `.env` — environment variables (not committed)

Getting started (development)

1) Install backend dependencies (root):

```bash
npm install
```

2) Install frontend dependencies and run frontend dev server (from root):

```bash
npm install --prefix frontend
npm run dev --prefix frontend
```

3) Start backend (dev):

```bash
npm run dev
```

The backend dev script runs `nodemon backend/index.js` (see `package.json`). The frontend uses Vite — open the Vite dev URL (usually `http://localhost:5173`).

Environment variables

Create a `.env` file in the project root (or `backend/.env`) with at least the following keys (names are indicative — match your code):

```env
MONGO_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
PORT=5000
CLOUDINARY_CLOUD_NAME=<cloud_name>
CLOUDINARY_API_KEY=<api_key>
CLOUDINARY_API_SECRET=<api_secret>
```

API overview (quick)
- User routes — registration, login, profile, follow/unfollow (defined in `backend/routes/user.route.js`)
- Post routes — create, read, update, delete posts, likes, comments (defined in `backend/routes/post.route.js`)
- Message routes — send/receive messages, conversation endpoints (defined in `backend/routes/message.route.js`)

Data models (high level)
- User: name, username, email, password (hashed), avatar, bio, followers, following
- Post: author, caption, image(s), likes, comments, createdAt
- Comment: author, post, text, createdAt
- Conversation: participants, lastMessage
- Message: sender, receiver/conversation, text, read, createdAt

Realtime (Socket.IO)
- Socket code lives in `backend/socket/socket.js`. It manages user connections, message emit/receive and broadcasts for the chat UI in the frontend.

Frontend notes
- Built with Vite + React and Tailwind CSS for styling.
- State is managed with Redux; slices located at `frontend/src/redux/`.
- Main pages/components: `Feed`, `Profile`, `ChatPage`, `CreatePost`, `Login`, `Signup`, `ProtectedRoutes`.
- Custom hooks for data fetching and RTM: `frontend/src/hooks/`.

Build & production
- To build the frontend and prepare server for production, run from the root:

```bash
npm run build
```

The `build` script installs dependencies and runs the frontend build (`npm run build --prefix frontend`). You can then serve the frontend static files from the backend (adjust `backend/index.js` to serve `frontend/dist` if desired).

Tips & troubleshooting
- If image processing fails when uploading, ensure `sharp` is installed and compatible with your platform.
- If Cloudinary uploads fail, verify the cloud name, key and secret in `.env`.
- Check CORS settings in `backend/index.js` when debugging cross-origin issues.

Useful file references
- Server entry: [backend/index.js](backend/index.js)
- Socket implementation: [backend/socket/socket.js](backend/socket/socket.js)
- Frontend entry: [frontend/main.jsx](frontend/src/main.jsx)
- Redux store: [frontend/src/redux/store.js](frontend/src/redux/store.js)
