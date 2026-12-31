# 📋 TaskBoard

A clean, interactive React frontend application for managing daily tasks and todos, designed with a modular component architecture and seamless REST API integration.

## ✨ Features

* **Task Management:** Create, view, update, and delete daily todo items through an intuitive interface.
* **User Authentication Flow:** Supports login/logout state and authenticated session handling for personalized task lists.
* **Modular React Architecture:** Organized into dedicated `todo` components for clean separation of UI, routing, and API service calls.
* **Full-Stack Ready:** Built to integrate directly with a Spring Boot REST API backend.

## 🛠️ Tech Stack

* **Frontend:** React (bootstrapped with Create React App)
* **Styling:** Custom CSS (`App.css`, `index.css`)
* **HTTP Client & Routing:** React Router & Axios / Fetch API *(configured inside `components/todo`)*

## 📂 Project Structure

```text
src/
├── components/
│   └── todo/           # Core TodoApp, Login, ListTodos, Header, Footer, and API services
├── App.js              # Root application entry rendering TodoApp
├── App.css             # Application-level styling
└── index.js            # React DOM entry point
```

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```

2. **Navigate to the project directory:**
   ```bash
   cd TaskBoard
   ```

3. **Install dependencies:**
   ```bash
   npm install
   ```

4. **Start the development server:**
   ```bash
   npm start
   ```
   Open http://localhost:3000 to view it in your browser.
