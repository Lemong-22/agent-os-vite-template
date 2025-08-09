# Best Practices & Architectural Principles for LE-REMINDER

This document outlines the core principles for designing and building software in this project. The AI agent should use these principles to guide its architectural decisions.

## 1. Component-Based Architecture

- **Decomposition**: Break down complex UIs into small, reusable, and independent components. For example, a task list should be composed of multiple `TaskItem` components.
- **Single Responsibility**: Each component should have one single, clear purpose.

## 2. State Management

- **Local State First**: For state that is only used within a single component, use the `useState` or `useReducer` hooks.
- **Avoid Premature Optimization**: Do not introduce a global state management library (like Redux or Zustand) until there is a clear and demonstrated need for it (i.e., complex state sharing between many distant components).

## 3. Firebase Integration

- **Isolate Logic**: Encapsulate Firebase logic within custom hooks. For example, create a `useAuth.js` hook to manage authentication state and a `useFirestore.js` hook for CRUD operations. This keeps components clean and focused on the UI.
- **Security First**: All database interactions must respect Firebase Security Rules. Never trust client-side input. Data validation should happen in the security rules where possible.
- **API Keys**: **CRITICAL**: Never hard-code Firebase API keys or other secrets directly in the source code. All secrets must be loaded from environment variables (`.env` files) and these files must be listed in `.gitignore`.

## 4. Version Control (Git)

- **Frequent Commits**: Commit changes frequently with small, logical units of work.
- **Clear Commit Messages**: Write descriptive commit messages following the Conventional Commits standard.
  - `feat:` for a new feature.
  - `fix:` for a bug fix.
  - `docs:` for documentation changes.
  - `style:` for formatting changes.
  - `refactor:` for code changes that neither fix a bug nor add a feature.
  - `chore:` for build process or tooling updates.