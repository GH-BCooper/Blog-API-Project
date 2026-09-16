# 📝 Blog Management Web Application

A full-stack blog management application built using Node.js, Express.js, EJS, Axios, and REST APIs.  
The application allows users to create, edit, update, view, and delete blog posts dynamically.

---

# 🚀 Features

- Create new blog posts
- View all blog posts
- Edit existing blog posts
- Delete blog posts
- RESTful API integration
- Dynamic EJS templating
- In-memory database storage
- Responsive frontend rendering
- Error handling for API operations

---

# 🛠️ Technologies Used

- Node.js
- Express.js
- EJS
- Axios
- Body Parser
- HTML5
- CSS3

---

# 📁 Project Structure

```bash id="d7m2qx"
Blog-Management-App/
│
├── public/
│   └── styles/
│       └── main.css
│
├── views/
│   ├── index.ejs
│   └── modify.ejs
│
├── index.js
├── render.yaml
├── package.json
└── README.md




⚙️ Application Architecture

The application runs as a single Express server (index.js) that both renders the
EJS pages and exposes the CRUD JSON API from one process, listening on the port
given by the PORT environment variable (defaults to 3000 for local development).

🔥 CRUD Functionalities
Create Post

Users can create a new blog post using a form.

Route
POST /api/posts
Read All Posts

Fetches and displays all blog posts.

Route
GET /posts
Read Single Post

Fetches a specific post using its ID.

Route
GET /posts/:id
Update Post

Updates selected fields of an existing post.

Route
PATCH /posts/:id
Delete Post

Deletes a blog post permanently.

Route
DELETE /posts/:id
⚙️ Core Concepts Used
Express.js Routing

Used for:

Page rendering
API endpoints
Dynamic route handling
Axios API Requests

Axios is used to:

Fetch posts
Create posts
Update posts
Delete posts

Example:

const response = await axios.get(`${API_URL}/posts`);
EJS Templating

Dynamic rendering is done using EJS:

<%= post.title %>
<%= post.content %>
Middleware Usage

Body Parser middleware handles:

JSON data
Form submissions
app.use(bodyParser.urlencoded({ extended: true }));





▶️ Installation & Setup
1. Clone the Repository
git clone YOUR_REPOSITORY_LINK
2. Navigate into the Project Folder
cd Blog-Management-App
3. Install Dependencies
npm install
4. Start the Server
npm start
🌍 Open in Browser





Visit:

http://localhost:3000

---

# 🌐 Hosting / Deployment

The app is a single Node/Express process with **in-memory storage** — all posts
reset whenever the process restarts, and multiple instances won't share data.
That's fine for a demo/portfolio deployment, but don't rely on posts persisting.

## Deploy to Render (recommended)

1. Push this repository to GitHub.
2. Go to [render.com](https://render.com), sign in, and click **New +** → **Blueprint**.
3. Point it at your repo — Render detects `render.yaml` and configures the
   service automatically (build command `npm install`, start command `npm start`).
   - Alternatively, create the service manually as a **Web Service** with:
     - Build Command: `npm install`
     - Start Command: `npm start`
4. Render assigns a `PORT` environment variable automatically; the app already
   reads `process.env.PORT`, so no extra configuration is needed.
5. Deploy — Render gives you a public URL (e.g. `https://blog-management-app.onrender.com`).

## Deploy elsewhere (Railway, Fly.io, a VPS, etc.)

Any host that runs a persistent Node process works the same way:

```bash
npm install
npm start
```

Just make sure the platform sets a `PORT` environment variable (or set one
yourself) — the app listens on `process.env.PORT`, falling back to `3000`
locally.

Serverless platforms (Vercel, Netlify Functions, AWS Lambda) are **not** a
good fit here, since the in-memory post data would reset on every cold start.