# InterviewAI Web 🎯🤖

An AI-powered technical interview preparation and resume evaluation platform built with **React**, **Node.js**, **Express**, **MongoDB**, and the **Google Gemini API**.

---

## 🚀 Features

- **AI Mock Interviews**: Conduct interactive technical interviews tailored to specific job roles, tech stacks, and experience levels using Google Gemini.
- **Resume Evaluation & Parsing**: Upload resume PDFs to parse candidate skills, experience, and projects for customized interview question generation.
- **Detailed Interview Reports & Feedback**: Generate comprehensive evaluation reports with actionable feedback and PDF export.
- **User Authentication**: Secure JWT-based user signup/login with encrypted password hashing (`bcryptjs`) and HTTP-only cookies.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [React 19](https://react.dev/) + [Vite](https://vitejs.dev/)
- **Routing**: [React Router v7](https://reactrouter.com/)
- **Styling**: SCSS / Sass
- **HTTP Client**: Axios

### Backend
- **Runtime**: Node.js & [Express 5](https://expressjs.com/)
- **AI Integration**: [@google/genai](https://www.npmjs.com/package/@google/genai) (Google Gemini SDK)
- **Database**: [MongoDB](https://www.mongodb.com/) via [Mongoose](https://mongoosejs.com/)
- **PDF Processing & Generation**: `pdf-parse` & `puppeteer`
- **Validation**: [Zod](https://zod.dev/)
- **Authentication**: `jsonwebtoken`, `bcryptjs`, `cookie-parser`

---

## 📦 Project Structure

```text
gen-ai-interview/
├── Backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── app.js
│   ├── server.js
│   └── package.json
└── Frontend/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   └── App.jsx
    ├── index.html
    └── package.json
```

---

## ⚡ Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB instance (local or MongoDB Atlas)
- Google Gemini API Key

### 1. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file inside the `Backend/` directory:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_google_gemini_api_key
```

Run the backend development server:

```bash
npm run dev
```

### 2. Frontend Setup

```bash
cd ../Frontend
npm install
npm run dev
```

The frontend will start on `http://localhost:5173`.

---

## 📄 License

ISC
