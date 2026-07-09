# TypeScript Project Checklist for Next.js

Use this checklist while building your project to ensure you're applying TypeScript correctly throughout your application.

---

# 📌 1. Component Props

Define the props that a component receives.

```tsx
interface ButtonProps {
  title: string;
  disabled?: boolean;
}

const Button = ({ title, disabled }: ButtonProps) => {
  return <button disabled={disabled}>{title}</button>;
};
```

---

# 📌 2. Component Return Type

Define what a component returns (optional but good practice).

```tsx
const Navbar = (): JSX.Element => {
  return <nav>Navbar</nav>;
};
```

or

```tsx
const Navbar = (): React.ReactElement => {
  return <nav>Navbar</nav>;
};
```

---

# 📌 3. Function Parameters

Always type function parameters.

```ts
function add(a: number, b: number): number {
  return a + b;
}
```

---

# 📌 4. Function Return Types

Explicitly define return types whenever possible.

```ts
function getFullName(name: string): string {
  return name;
}
```

---

# 📌 5. Arrow Functions

```ts
const multiply = (a: number, b: number): number => {
  return a * b;
};
```

---

# 📌 6. useState

Type your state when TypeScript cannot infer it.

```tsx
const [count, setCount] = useState<number>(0);
```

```tsx
const [user, setUser] = useState<User | null>(null);
```

```tsx
const [events, setEvents] = useState<Event[]>([]);
```

---

# 📌 7. useRef

```tsx
const inputRef = useRef<HTMLInputElement>(null);
```

---

# 📌 8. Event Handlers

```tsx
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  console.log(e.target.value);
};
```

```tsx
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};
```

---

# 📌 9. useReducer

```ts
interface State {
  count: number;
}

type Action = { type: "increment" } | { type: "decrement" };
```

---

# 📌 10. Context API

```ts
interface AuthContextType {
  user: User | null;
  login: () => void;
  logout: () => void;
}
```

---

# 📌 11. API Response Types

```ts
interface ApiResponse<T> {
  success: boolean;
  data: T;
}
```

---

# 📌 12. Async Functions

```ts
async function getEvents(): Promise<Event[]> {
  return [];
}
```

---

# 📌 13. Objects

```ts
const event: Event = {
  id: 1,
  title: "TypeScript Workshop",
};
```

---

# 📌 14. Arrays

```ts
const events: Event[] = [];
```

---

# 📌 15. Form Data Types

```ts
interface EventFormData {
  title: string;
  date: string;
  location: string;
}
```

---

# 📌 16. Custom Hooks

```tsx
function useCounter(): {
  count: number;
  increment: () => void;
} {
  // ...
}
```

---

# 📌 17. Generic Hooks

```tsx
function useFetch<T>() {
  // ...
}
```

---

# 📌 18. Utility Functions

```ts
function findById<T extends { id: number }>(
  items: T[],
  id: number,
): T | undefined {
  return items.find((item) => item.id === id);
}
```

---

# 📌 19. Interfaces

```ts
interface Event {
  id: number;
  title: string;
}
```

---

# 📌 20. Type Aliases

```ts
type EventStatus = "Upcoming" | "Completed";
```

---

# 📌 21. Enums

```ts
enum UserRole {
  ADMIN,
  USER,
}
```

---

# 📌 22. Generic Components

```tsx
interface TableProps<T> {
  data: T[];
}
```

---

# 📌 23. Generic Functions

```ts
function identity<T>(value: T): T {
  return value;
}
```

---

# 📌 24. Utility Types

```ts
type UpdateEvent = Partial<Event>;
```

```ts
type EventPreview = Pick<Event, "id" | "title">;
```

```ts
type EventWithoutDescription = Omit<Event, "description">;
```

---

# 📌 25. React Children

```tsx
interface LayoutProps {
  children: React.ReactNode;
}
```

---

# 📌 26. Dynamic Route Params (Next.js)

```ts
interface PageProps {
  params: {
    id: string;
  };
}
```

---

# 📌 27. Search Params (Next.js)

```ts
interface SearchParams {
  search?: string;
  category?: string;
}
```

---

# 📌 28. Callback Functions

```tsx
interface ButtonProps {
  onClick: () => void;
}
```

---

# 📌 29. Optional Properties

```ts
interface CardProps {
  title: string;
  image?: string;
}
```

---

# 📌 30. Readonly Properties

```ts
interface User {
  readonly id: number;
}
```

---

# 📌 31. Union Types

```ts
type Status = "pending" | "approved" | "rejected";
```

---

# 📌 32. Intersection Types

```ts
type AdminUser = User & Admin;
```

---

# 📌 33. Literal Types

```ts
type Theme = "light" | "dark";
```

---

# 📌 34. Configuration Objects

```ts
interface NavItem {
  label: string;
  href: string;
}
```

---

# 📌 35. Constants

```ts
const API_URL: string = "https://api.example.com";
```

---

## 🎯 Goal

By completing every item in this checklist, you'll gain practical experience with the most commonly used TypeScript features in a modern **Next.js + React** application and build a strong foundation for larger, production-ready projects.
