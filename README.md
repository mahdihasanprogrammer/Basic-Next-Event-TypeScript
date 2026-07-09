# 🎯 TypeScript & Next.js Learning Repository

Welcome to the **TypeScript & Next.js Learning Repository**! This repository is designed as a complete hands-on learning resource for beginners who want to master **TypeScript** while building modern web applications with **Next.js**.

This is **not** a copy-and-paste tutorial. Instead, it is a structured learning guide that encourages you to understand concepts, solve problems independently, and apply best practices throughout the development process.

---

# 📚 What You'll Learn

By working through this repository, you will gain practical experience with:

## TypeScript Fundamentals

- TypeScript Installation & Setup
- TypeScript Compiler (`tsc`)
- `tsconfig.json`
- Primitive Types
- Object Types
- Special Types (`any`, `unknown`, `void`, `never`, etc.)
- Type Aliases
- Interfaces
- Type vs Interface
- Extending Interfaces
- Declaration Merging
- Functions
- Function Types
- Generics
- Generic Constraints
- Utility Types
- Enums
- Union Types
- Intersection Types
- Literal Types
- Type Inference
- Type Assertions

## Next.js Fundamentals

- Project Setup
- App Router
- File-Based Routing
- Layouts
- Pages
- Components
- Server Components
- Client Components
- Dynamic Routes
- Navigation
- Static Assets
- Folder Structure

---

# 🚀 Project Goal

Throughout this repository, you will build a **production-style Event Management System** while learning modern TypeScript and Next.js development.

The focus is not only on making the application work but also on writing **clean, maintainable, scalable, and type-safe code**.

---

# 🎯 Learning Objectives

After completing this repository, you should be able to:

- Understand how TypeScript works with React and Next.js.
- Build reusable and type-safe React components.
- Design scalable project structures.
- Create and reuse interfaces and types.
- Write strongly typed functions.
- Use generics effectively.
- Apply utility types in real-world scenarios.
- Follow modern Next.js development practices.
- Build maintainable applications with confidence.

---

# 🏗️ Project Overview

You will build an **Event Management System** that includes features such as:

- Home Page
- Event Listing
- Event Details
- Create Event
- Update Event
- Delete Event
- Search Events
- Filter Events
- Responsive Navigation
- Reusable Components
- Empty States
- Loading States
- Error Handling

Initially, all data will be stored locally to help you focus on TypeScript concepts before integrating a backend or database.

---

# 🛠 Tech Stack

- Next.js
- React
- TypeScript
- Tailwind CSS
- MongoDB
- Firebase

---

# 🚀 Getting Started

## 1. Clone the Repository

```bash
git clone <repository-url>

cd project-name
```

---

## 2. Install Dependencies

```bash
npm install
```

---

## 3. Start Development Server

```bash
npm run dev
```

Open your browser and visit:

```
http://localhost:3000
```

---

## 4. Build the Project

```bash
npm run build
```

---

## 5. Run Production Build

```bash
npm start
```

---

# 📌 Coding Guidelines

Please follow these guidelines throughout the project.

## TypeScript

- Always use TypeScript.
- Avoid using `any` unless absolutely necessary.
- Prefer `interface` for object structures.
- Use `type` for unions and aliases.
- Use Generics where appropriate.
- Use Utility Types instead of rewriting types.
- Keep your code strongly typed.

---

## React

- Create reusable components.
- Keep components small and focused.
- Separate UI and business logic.
- Use descriptive component names.
- Pass properly typed props.

---

## Project Structure

- Organize code into meaningful folders.
- Keep interfaces and types in dedicated files.
- Separate reusable utilities.
- Keep components modular.

---

# 📂 Naming Conventions

## Components

```tsx
EventCard.tsx;

Navbar.tsx;

Footer.tsx;

EventForm.tsx;
```

---

## Interfaces

```ts
interface Event {}

interface User {}
```

---

## Types

```ts
type EventStatus = "Upcoming" | "Ongoing" | "Completed";
```

---

## Functions

```ts
createEvent();

updateEvent();

deleteEvent();

getEventById();
```

---

# 🎓 Best Practices

- Use meaningful variable names.
- Keep functions small.
- Prefer composition over duplication.
- Always fix TypeScript errors.
- Avoid unnecessary `any`.
- Keep interfaces reusable.
- Write clean and readable code.
- Follow consistent formatting.

---

# 🚧 Future Improvements

After completing the project, consider adding:

- Authentication
- Database Integration
- API Routes
- Server Actions
- Dashboard
- Role-Based Authorization
- Pagination
- Search & Filtering

---

# 🤝 Contributing

Contributions are welcome!

If you find bugs or have ideas for improvements:

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Open a Pull Request.

---

# 📖 Resources

- TypeScript Documentation (Notion)
- Next.js Documentation
- MongoDB with Next.js Documentation
- Firebase with Next.js Documentation

---

# ⭐ Final Note

The goal of this repository is to help you **learn by building**.

Don't just copy the code—understand **why** it works, experiment with it, and try extending it with your own ideas.

Learning TypeScript and Next.js is a journey. Build consistently, practice often, and don't be afraid to make mistakes.

Happy Coding!
