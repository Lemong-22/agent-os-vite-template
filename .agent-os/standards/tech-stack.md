# Tech Stack for LE-REMINDER

This document outlines the official technologies approved for the LE-REMINDER project. The AI agent must adhere strictly to this stack.

## 1. Frontend (Client-Side)

The frontend is the user-facing part of the application, running in the browser.

- **UI Library: React**
  - The primary library for building all user interfaces and managing component state. All UI must be built as React components.
- **Build Tool & Dev Server: Vite**
  - Used for running the local development server (`npm run dev`) and for bundling the application for production. Do not use Create React App or other build tools.
- **Styling: Tailwind CSS**
  - All styling must be done using Tailwind's utility classes directly within the JSX. Avoid writing custom CSS files unless absolutely necessary for a very complex, reusable component style.

## 2. Backend (Server-Side)

This project uses a "serverless" backend architecture provided by Google Firebase. No custom server (like Node.js/Express) should be built.

- **Platform: Firebase**
  - **Authentication: Firebase Authentication** is the sole provider for user sign-up, login, and session management.
  - **Database: Firestore** is the real-time NoSQL database for all user data, including tasks. Data models should be designed for Firestore's collection/document structure.
  - **Push Notifications: Firebase Cloud Messaging (FCM)** is the designated service for sending reminders (to be implemented in a future phase).

## 3. Development Environment & Tooling

These are the foundational tools for the project's workflow.

- **Version Control: Git & GitHub**
  - All code changes must be tracked with Git. The central repository is hosted on GitHub.
- **Runtime & Package Manager: Node.js & npm**
  - The project relies on Node.js to run development tools. `npm` is the exclusive package manager for installing and managing all dependencies (React, Firebase, etc.). Do not use Yarn or other package managers.