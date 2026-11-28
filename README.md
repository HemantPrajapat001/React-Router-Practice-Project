# React Router Practice Project

<sub>📚 Learning Project · Built for educational purposes</sub>

This is a **learning project** developed while following Hitesh Choudhary's React Router tutorial. The main purpose of building this project was to understand and practice React Router concepts through hands-on implementation.

It is not intended to be a production-ready application. It is part of my journey toward strengthening my React development skills.

## 🚀 Tech Stack

- React 19
- React Router DOM 7
- Vite
- Tailwind CSS 4
- JavaScript (ES6+)

## ✨ Features

- **Client-Side Routing:** Navigate between pages without reloading the application.
- **Nested Routes:** Implemented nested routing using `createBrowserRouter` and `createRoutesFromElements`.
- **Shared Layout:** Reusable Header and Footer components with React Router's `Outlet`.
- **Active Navigation:** Used `NavLink` to highlight the currently active navigation link.
- **Dynamic Routing:** Used `useParams` to extract dynamic user IDs from URL parameters.
- **Data Loading:** Used React Router's loader functionality and `useLoaderData` to fetch GitHub profile information.
- **Responsive UI:** Styled using Tailwind CSS.

## 📂 Project Structure

```text
react-router/
├── public/
├── src/
│   ├── components/
│   │   ├── About/
│   │   ├── Contact/
│   │   ├── Footer/
│   │   ├── Github/
│   │   ├── Header/
│   │   ├── Home/
│   │   └── User/
│   ├── loaders/
│   │   └── githubInfoLoader.js
│   ├── Layout.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## 🛣️ Application Routes

| Route | Component | Description |
|---|---|---|
| `/` | Home | Home page |
| `/about` | About | About page |
| `/contact` | Contact | Contact page |
| `/user/:userid` | User | Displays dynamic user ID |
| `/github` | Github | Displays GitHub profile information |

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd react-router
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

**5. Open the application**

Visit the local URL provided by Vite in your terminal.

## 📚 React Router Concepts Practiced

- `createBrowserRouter`
- `createRoutesFromElements`
- `RouterProvider`
- `Route`
- `Outlet`
- `Link`
- `NavLink`
- `useParams`
- `useLoaderData`
- Route Loaders

## 🎯 Learning Objective

To gain practical experience with React Router and understand how routing, nested layouts, dynamic URLs, navigation, and data loading work in React applications.

## 🙌 Acknowledgement

Thanks to **Hitesh Choudhary** for the tutorial and learning resources that helped me build this project.

---

**Note:** This repository is created purely for learning and educational purposes as part of my React development journey.

**Learning React, one project at a time! 🚀**
