# Chatly – Real-Time Chat Application

Chatly is a full-stack real-time messaging application built using the MERN stack. It allows users to communicate instantly, share images, manage their profiles, and see other users' online status.

## 1. Features

- User registration and login.
- JWT-based authentication.
- Secure HTTP-only authentication cookies.
- Real-time messaging using Socket.IO.
- Online/offline user status.
- Image sharing in conversations.
- Profile management and profile image uploads.
- Persistent message storage.
- Input validation and error handling.

## 2. Technology Stack

**Frontend**
- React.js
- Vite
- Redux Toolkit
- React Router
- Axios

**Backend**
- Node.js
- Express.js
- Socket.IO
- JWT
- Bcrypt
- Multer

**Database and Storage**
- MongoDB
- Mongoose
- Cloudinary

**Development Tools**
- Git and GitHub
- VS Code
- CodeZero
- GitHub Copilot

## 3. Project Architecture

The application follows a frontend-backend architecture.

- React provides the user interface.
- Axios communicates with the Express REST APIs.
- Express handles authentication, users and messages.
- MongoDB stores user, conversation and message information.
- Socket.IO provides real-time communication.
- Cloudinary stores uploaded images.

**Application flow:**

React Frontend → Express API → Controllers → MongoDB / Cloudinary

Real-time communication:

React Socket.IO Client ↔ Socket.IO Server

## 4. Project Structure

```text
Chatly/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── socket/
│   ├── public/
│   └── index.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   └── customHooks/
│   └── package.json
│
├── .gitignore
└── README.md
```

## 5. Installation and Setup

**Prerequisites**
- Node.js and npm
- MongoDB Atlas account or MongoDB instance
- Cloudinary account

**Clone the repository**

```bash
git clone https://github.com/surajj0021/Chatly.git
cd Chatly
```

**Install backend dependencies**

```bash
cd backend
npm install
```

**Install frontend dependencies**

Open another terminal:

```bash
cd frontend
npm install
```

**Environment configuration**

Create `backend/.env` and configure the following variables:

```env
PORT=8000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
```

Never upload your `.env` file or expose secret credentials publicly.

## 6. Running the Application

**Start the Backend**

Open a terminal:

```bash
cd backend
npm run dev
```

The backend server will start on the configured port.

**Start the Frontend**

Open a second terminal:

```bash
cd frontend
npm run dev
```

Open the local frontend URL displayed in the terminal, usually:

```text
http://localhost:5173
```

Make sure MongoDB and Cloudinary environment variables are configured correctly before starting the application.
## 7. Screenshots and Demo

### Login Page
![Login Page](screenshots/login.png)

### Sign Up Page
![Sign Up Page](screenshots/signup.png)

### Home Page
![Home Page](screenshots/home.png)

### Real-Time Messaging
![Real-Time Messaging](screenshots/messaging.png)

### Image Sharing
![Image Sharing](screenshots/image-sharing.png)

### Profile Management
![Profile Management](screenshots/profile.png)

**Live Demo:** https://chatly-rho-mocha.vercel.app

**GitHub Repository:** https://github.com/surajj0021/Chatly
## 8. AI-Assisted Development Experience

AI tools were used during the assessment to understand the existing project, review implementation quality, analyze workflows and improve documentation planning.

CodeZero was used with GitHub Copilot for the following activities:

1. **Architecture Analysis:** Analyzed frontend, backend, database, authentication, Socket.IO and API architecture.
2. **Code Quality Review:** Reviewed validation, error handling, security and possible performance issues.
3. **Testing Analysis:** Examined signup, login, messaging, online status, image uploads and persistence workflows.
4. **Improvement Planning:** Prepared a prioritized plan for potential improvements.
5. **Documentation Review:** Reviewed README requirements and identified missing documentation.

AI-generated recommendations were reviewed as part of the development process. No unverified AI suggestions are presented as completed code changes.

## 9. Testing

The following workflows were manually tested:

- User registration.
- User login and incorrect password handling.
- Empty form validation.
- Real-time messaging between two sessions.
- Image upload.
- Online/offline status.
- Profile updates.
- Message persistence after page refresh.

These workflows were manually tested on the deployed application.

## 10. CodeZero Assessment Evidence

The following screenshots document the five CodeZero activities performed during the assessment.

### Activity 1: Project Architecture Analysis

![Activity 1 Prompt](screenshots/codezero-activity-1-prompt.png)

![Activity 1 Response](screenshots/codezero-activity-1-response.png)

### Activity 2: Code Quality and Error Handling Review

![Activity 2 Prompt](screenshots/codezero-activity-2-prompt.png)

![Activity 2 Response](screenshots/codezero-activity-2-response.png)

### Activity 3: Testing and Workflow Analysis

![Activity 3 Prompt](screenshots/codezero-activity-3-prompt.png)

![Activity 3 Response](screenshots/codezero-activity-3-response.png)

### Activity 4: Improvement Planning

![Activity 4 Prompt](screenshots/codezero-activity-4-prompt.png)

![Activity 4 Response](screenshots/codezero-activity-4-response.png)

### Activity 5: Documentation Review

![Activity 5 Prompt](screenshots/codezero-activity-5-prompt.png)

![Activity 5 Response](screenshots/codezero-activity-5-response.png)