# Code Style Guide for LE-REMINDER

This guide defines the coding conventions for the project. The AI agent must follow these rules to ensure code is clean, consistent, and readable.

## 1. React & JSX

- **Components**: Always use **Functional Components** with **React Hooks**. Class components are not allowed.
- **File Naming**: Component files must use **PascalCase** and the `.jsx` extension (e.g., `TaskItem.jsx`, `Header.jsx`).
- **Component Naming**: Component function names must match the file name (e.g., `function TaskItem() { ... }`).
- **Props**: Use destructuring for props in the component's function signature for better readability.

## 2. JavaScript (General)

- **Variables**: Prefer `const` by default. Use `let` only when a variable needs to be reassigned. `var` is forbidden.
- **Naming Convention**: Use **camelCase** for all variables and functions (e.g., `const userTasks`, `function getTasks()`).
- **Modularity**: Keep functions small and focused on a single task. Import/export modules using ES6 syntax (`import`/`export`).

## 3. Tailwind CSS

- **Utility-First**: Apply utility classes directly in the `className` attribute.
- **Class Ordering**: Group related classes together for readability. A suggested order is: Layout (grid, flex) -> Sizing (w, h) -> Spacing (p, m) -> Typography (text, font) -> Colors (bg, text) -> Borders (border, rounded) -> Effects (shadow).
- **Custom CSS**: Avoid creating separate `.css` files. If a complex, reusable style is needed, consider creating a custom component that encapsulates the styled element.

## 4. Formatting

- **Auto-formatting**: The project should be configured with Prettier and ESLint to automatically enforce code style on save. All generated code must be valid according to these formatters.