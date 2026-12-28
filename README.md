# AI-Powered Evangadi Forum

An interactive, full-stack discussion platform that connects developers and learners through community-driven questions, answers, and AI-assisted writing.

## Overview

AI-Powered Evangadi Forum is a web-based community platform designed to help users ask technical questions, share knowledge, and engage in meaningful discussions.

The project combines traditional forum functionality with AI-powered assistance to improve the quality of questions and make community participation easier.

## Features

- **User Authentication:** Account registration and login.
- **Community Discussions:** Ask questions and participate in discussions.
- **Answers and Interactions:** Share knowledge by responding to questions.
- **AI Question Draft Coach:** Uses Google's Gemini AI to help users improve their question drafts.
- **User Profiles:** Manage personal profile information and avatars.
- **Email Integration:** Supports email-related account functionality.
- **Document Support:** Backend functionality for handling private PDF documents.
- **Responsive Interface:** Designed for accessible use across different screen sizes.

## Technology Stack

**Frontend**
- React
- Vite
- React Router
- Axios
- Framer Motion
- Lucide React

**Backend**
- Node.js
- Express.js
- MySQL
- JWT Authentication
- bcryptjs
- Express Validator
- Multer

**AI Integration**
- Google Gemini API (`@google/genai`)

**Deployment**
- Vercel — Frontend
- Render — Backend
- TiDB Cloud — Database

## Live Demo

- **Frontend:** https://ai-powered-forum-iota.vercel.app/
- **Backend:** https://ai-powered-forum-x6c2.onrender.com/
- **Backend Health Check:** https://ai-powered-forum-x6c2.onrender.com/health

## Project Structure

```text
ai-powered-evangadi-forum/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── db/
│   ├── src/
│   ├── uploads/
│   ├── index.js
│   └── package.json
│
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MySQL-compatible database
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/Robi-sol-dev/ai-powered-forum.git
cd ai-powered-forum
```

### 2. Install frontend dependencies

```bash
cd frontend
npm install
```

### 3. Install backend dependencies

```bash
cd ../backend
npm install
```

### 4. Configure environment variables

Create the appropriate `.env` files in the frontend and backend directories.

Configure your database credentials, authentication secrets, AI API key, email settings, and frontend API URL according to your environment configuration.

Never commit real credentials to GitHub.

### 5. Run the backend

```bash
cd backend
npm start
```

### 6. Run the frontend

In another terminal:

```bash
cd frontend
npm run dev
```

## Purpose and Learning Outcomes

This project demonstrates practical experience with:

- Full-stack web application development.
- REST API development and integration.
- Authentication and authorization.
- Relational database management.
- Third-party AI API integration.
- File uploading and backend processing.
- Deployment of frontend and backend services.

## Author

**Robel Solomon**

Computer Science Student | Full-Stack Developer

GitHub: https://github.com/Robi-sol-dev

---

*Built as a collaborative learning project to explore modern web development and practical AI integration.*
