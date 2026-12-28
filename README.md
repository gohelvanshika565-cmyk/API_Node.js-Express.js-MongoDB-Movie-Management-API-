# 🎬 Movie Management API

A RESTful Movie Management API built using **Node.js, Express.js, and MongoDB**. This project allows users to manage movie records with CRUD operations and movie poster uploads.

## 🚀 Features

- Add a new movie
- Get all movies
- Get a single movie by ID
- Update movie details
- Delete a movie
- Upload movie posters
- Update movie posters
- Delete movie posters
- Store movie information in MongoDB

## 🛠️ Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- Multer
- dotenv

## 📁 Project Structure

```text
NODE-JS-PROJECT/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── movieController.js
│
├── middleware/
│   └── upload.js
│
├── models/
│   └── movie.js
│
├── routes/
│   └── movieroutes.js
│
├── uploads/
│
├── server.js
├── package.json
├── package-lock.json
└── .env
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/gohelvanshika565-cmyk/API_Node.js-Express.js-MongoDB-Movie-Management-API-.git
```

**2. Open the project folder**

```bash
cd API_Node.js-Express.js-MongoDB-Movie-Management-API-
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file:

```env
PORT=3000
MONGO_URL=mongodb://127.0.0.1:27017/movieDB
```

**5. Start the server**

```bash
node server.js
```

Server will run on:

`http://localhost:3000`

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome message |
| POST | `/addMovie` | Add a movie |
| GET | `/movies` | Get all movies |
| GET | `/movies/:id` | Get movie by ID |
| PUT | `/editMovie/:id` | Update movie |
| DELETE | `/deleteMovie/:id` | Delete movie |
| DELETE | `/deleteImage/:id` | Delete movie poster |

## 🎥 Project Presentation

**Presentation Video:** [Watch Project Presentation](PASTE_YOUR_VIDEO_LINK_HERE)

## 👩‍💻 Developer

**Vanshika Gohel**

GitHub: [@gohelvanshika565-cmyk](https://github.com/gohelvanshika565-cmyk)

---

⭐ If you like this project, don't forget to give it a star!
