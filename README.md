# StyleHub Enterprise Product Management System

Welcome to **StyleHub**, a complete production-ready MERN Stack application featuring a sleek, responsive customer portal and a professional administrative console. This system incorporates JWT security, MongoDB connectivity, Multer file uploading, interactive dashboard analytics, and full CRUD controllers.

---

## Project Structure

```text
stylehub/
├── backend/
│   ├── config/           # Database configurations and seeds
│   ├── controllers/      # Business logic handlers
│   ├── middleware/       # JWT and upload handlers
│   ├── models/           # Mongoose Database models
│   ├── routes/           # Routing structures
│   ├── uploads/          # Physical directory for image assets
│   ├── .env              # Environment secrets
│   ├── server.js         # Entry node application
│   └── package.json      # Node scripts and modules
│
├── frontend/
│   ├── public/           # Static assets
│   ├── src/
│   │   ├── assets/       # Front-end design assets
│   │   ├── components/   # Reusable layouts (Navbar, Sidebar, etc.)
│   │   ├── context/      # React contexts (AuthProvider)
│   │   ├── pages/        # Route page views (Home, Dashboard, etc.)
│   │   ├── services/     # Axios client configuration (api.js)
│   │   ├── App.jsx       # Routing mappings
│   │   ├── index.css     # CSS styles and Tailwind layers
│   │   └── main.jsx      # Bootstrapper
│   ├── tailwind.config.js# Styling configurations
│   ├── postcss.config.js # CSS parsing configuration
│   ├── vite.config.js    # Vite compiler proxy rules
│   └── package.json      # React dependencies
│
├── StyleHub_API_Collection.postman_collection.json # API endpoints testing
├── StyleHub_API_Environment.postman_environment.json # Postman variables
└── api_documentation.md  # Detailed API specifications
```

---

## Tech Stack

### Frontend
* **Core:** React.js (Vite)
* **Routing:** React Router DOM
* **HTTP Client:** Axios (featuring request interceptors for automated JWT injection)
* **Styling:** Tailwind CSS (featuring class-based Dark Mode support)
* **Icons:** React Icons (Hi Icons)
* **Toasts:** React Toastify

### Backend
* **Core:** Node.js, Express.js
* **Database Object Modeling:** Mongoose, MongoDB Atlas
* **Security:** JWT (JSON Web Tokens), BcryptJS (password hashing)
* **File Handling:** Multer (multipart form handling for image asset uploading)
* **CORS:** Configuration for cross-origin compliance
* **Environment variables:** Dotenv

---

## Database Configuration

By default, the backend configures a local MongoDB connection fallback:
`mongodb://127.0.0.1:27017/StyleHubDB`

To configure a cloud database:
1. Create a cluster on **MongoDB Atlas**.
2. Create a database named `StyleHubDB` inside the cluster.
3. Retrieve your connection URI string.
4. Replace the `MONGO_URI` value inside the `backend/.env` file.

### Admin Autoseeding
On backend startup, the database seeding routine searches for existing admin records. If the collection is empty, a default admin account is created:
* **Username:** `admin`
* **Password:** `admin123` *(automatically hashed using Bcrypt before DB insertion)*

---

## Setup & Running Instructions

### Prerequisites
* Ensure **Node.js** (version 16 or newer) is installed.
* Ensure a running instance of **MongoDB** (local server or Atlas cluster).

### Step 1: Install Dependencies
Open a command prompt in the root of the project:

```bash
# Install backend modules
cd backend
npm install

# Install frontend modules
cd ../frontend
npm install
```

### Step 2: Configure Environment Variables
Inside `backend/.env`, modify values as needed:
```env
PORT=5001
MONGO_URI=YOUR_MONGODB_ATLAS_URI
JWT_SECRET=your_super_secret_key
```

### Step 3: Run the Servers
Open two terminal instances to run both services simultaneously:

**Terminal 1 (Backend Server):**
```bash
cd backend
npm run dev
```
*The API server will launch at `http://localhost:5001`.*

**Terminal 2 (Frontend React Client):**
```bash
cd frontend
npm run dev
```
*The Vite hot-reloading client will launch at `http://localhost:5173`.*

---

## Postman API Integration

A pre-packaged Postman integration suite is provided in the repository:
1. **StyleHub_API_Collection.postman_collection.json**
2. **StyleHub_API_Environment.postman_environment.json**

### How to use:
1. Launch **Postman**.
2. Click **Import** in the upper left, select both JSON files, and import them.
3. Select the environment dropdown in the top-right corner and choose **StyleHub API Environment**.
4. Run the **Admin Login** query inside the `Auth` folder first. The test script parses the response token and automatically updates the environment variable `{{TOKEN}}`.
5. Run other CRUD requests in the `Products` folder. The authorization token is automatically attached to requests as `Authorization: Bearer {{TOKEN}}`.
