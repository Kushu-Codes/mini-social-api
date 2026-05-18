# 📝 Mini Social Feed API

A simple backend-only social feed project built with Node.js, Express, and MongoDB.

Users can:
- Create posts
- View all posts in a feed

Built while learning backend development and REST APIs.

---

# 🚀 Features

- Create a post
- View all posts
- REST API structure
- MongoDB database integration
- Express server setup
- JSON request handling

---

# 🛠️ Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- Nodemon

---

# 📂 Routes

## Create Post

```http
POST /create-post
```

### Example Body

```json
{
  "title": "My First Post",
  "content": "Hello from backend development!"
}
```

---

## Get All Posts

```http
GET /posts
```

Returns all created posts.

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Kushu-Codes/mini-social-api.git
```

Go inside project:

```bash
cd YOUR-REPO-NAME
```

Install dependencies:

```bash
npm install
```

Create `.env` file:

```env
MONGO_URI=your_mongodb_connection_string
PORT=3000
```

Run server:

```bash
npm run dev
```

---

# 📌 Learning Goals

This project was built to practice:

- Backend fundamentals
- Express routing
- MongoDB integration
- API development
- CRUD operations
- REST principles

---

# 📖 Future Improvements

- User authentication
- Likes & comments
- JWT auth
- Validation
- Better error handling
- Frontend integration

---

# 👨‍💻 Author

Kushagra Dixit

GitHub: https://github.com/Kushu-Codes
