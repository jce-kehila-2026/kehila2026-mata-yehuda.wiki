# Installation Guide

## System Requirements

### Hardware Requirements

- Computer with at least 4 GB RAM
- Stable Internet connection

### Software Requirements

- Windows 10/11, macOS, or Linux
- Node.js (v18 or later)
- npm
- Git
- Google Chrome / Microsoft Edge / Mozilla Firefox

---

# Website Link

Production Website

https://matayehuda-frontend.onrender.com

GitHub Repository

https://github.com/jce-kehila-2026/kehila2026-mata-yehuda

---

# Local Installation

## Clone the repository

```bash
git clone https://github.com/jce-kehila-2026/kehila2026-mata-yehuda.git
```

Move into the project folder

```bash
cd kehila2026-mata-yehuda
```

Install dependencies

```bash
npm install
```

Start the frontend

```bash
npm run dev
```

The application will be available at

```
http://localhost:5173
```

---

# Backend

The project contains two backend services.

## Notification Server

```bash
cd notification-server

npm install

npm start
```

Runs on

```
http://localhost:3001
```

---

## Payment Server

```bash
cd payment-server

npm install

npm start
```

Runs on

```
http://localhost:5001
```

Both backend services must be running before using notification and payment features.

---

# Firebase

The project uses Firebase for:

- Authentication
- Firestore Database
- Cloud Messaging (FCM)
- Hosting (if applicable)

Before running the project:

1. Create a Firebase project.
2. Enable Authentication.
3. Enable Firestore Database.
4. Enable Cloud Messaging.
5. Download the Firebase configuration.

---

# Environment Variables (.env)

Create a file named

```
.env
```

inside the frontend project.

Example:

```env
VITE_FIREBASE_API_KEY=YOUR_API_KEY
VITE_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
VITE_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
VITE_FIREBASE_STORAGE_BUCKET=YOUR_STORAGE_BUCKET
VITE_FIREBASE_MESSAGING_SENDER_ID=YOUR_SENDER_ID
VITE_FIREBASE_APP_ID=YOUR_APP_ID
VITE_FIREBASE_VAPID_KEY=YOUR_VAPID_KEY
```

Never upload the `.env` file to GitHub.

---

# Deployment

The production website is deployed on Render.

If deployment settings need to be changed:

1. Log in to Render.
2. Select the project.
3. Update the deployment settings if needed.
4. Redeploy the application.

---

# Notes

- Make sure both backend servers are running.
- Make sure Firebase credentials are valid.
- Keep all API keys private.
- Do not commit `.env` files to GitHub.