
## **1. What is React Router?**

React Router is a library that allows React apps to have **multiple pages and URLs**, without full page reloads. It handles:

* Navigating between components (`pages`)
* URL parameters
* Nested routes
* Redirects

Think of it as the **navigation system** for React apps.

---

## **2. Installation**

Run in your project:

```bash
npm install react-router-dom
```

or with yarn:

```bash
yarn add react-router-dom
```

---

## **3. Basic Setup**

In your `index.js` (or `main.jsx` in newer React projects):

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App'

const root = ReactDOM.createRoot(document.getElementById('root'))
root.render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
)
```

* `BrowserRouter` wraps your app and **enables routing**.

---

## **4. Creating Routes**

In `App.jsx`:

```jsx
import React from 'react'
import { Routes, Route, Link } from 'react-router-dom'
import Home from './pages/Home'
import About from './pages/About'
import Contact from './pages/Contact'

const App = () => {
  return (
    <div>
      <nav className="bg-gray-200 p-4">
        <Link className="mr-4" to="/">Home</Link>
        <Link className="mr-4" to="/about">About</Link>
        <Link to="/contact">Contact</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
      </Routes>
    </div>
  )
}

export default App
```

* `Routes` replaces the old `Switch`.
* Each `Route` defines a **path** and a **component (`element`)**.
* `Link` replaces `<a>` to **navigate without page reload**.

---

## **5. Creating Pages**

Example: `Home.jsx`

```jsx
import React from 'react'

const Home = () => {
  return <h1 className="text-2xl font-bold mt-5">Home Page</h1>
}

export default Home
```

Do the same for `About.jsx` and `Contact.jsx`.

---

## **6. URL Parameters**

Sometimes you need dynamic routes:

```jsx
// App.jsx
<Route path="/user/:id" element={<User />} />

// User.jsx
import { useParams } from 'react-router-dom'

const User = () => {
  const { id } = useParams() // get URL param
  return <h1>User ID: {id}</h1>
}
```

* Navigate to `/user/123` → displays `User ID: 123`.

---

## **7. Nested Routes**

React Router v6 supports nested routes:

```jsx
// App.jsx
<Route path="/dashboard" element={<Dashboard />}>
  <Route path="profile" element={<Profile />} />
  <Route path="settings" element={<Settings />} />
</Route>
```

In `Dashboard.jsx`:

```jsx
import { Outlet, Link } from 'react-router-dom'

const Dashboard = () => {
  return (
    <div>
      <h1>Dashboard</h1>
      <nav>
        <Link to="profile">Profile</Link>
        <Link to="settings">Settings</Link>
      </nav>
      <Outlet /> {/* Renders nested route */}
    </div>
  )
}
```

* `Outlet` is where the nested child routes render.

---

## **8. Redirects / Navigation**

You can programmatically navigate using `useNavigate()`:

```jsx
import { useNavigate } from 'react-router-dom'

const Login = () => {
  const navigate = useNavigate()

  const handleLogin = () => {
    // After login, navigate to dashboard
    navigate('/dashboard')
  }

  return <button onClick={handleLogin}>Login</button>
}
```

* `navigate('/path')` replaces history entry.
* `navigate('/path', { replace: true })` replaces current entry (like redirect).

---

## **9. 404 Not Found Page**

Catch all unmatched routes:

```jsx
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<About />} />
  <Route path="/contact" element={<Contact />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

* `path="*"` matches everything else.
* Create `NotFound.jsx` page.

---

## **10. Protected Routes (Auth Example)**

You can guard routes:

```jsx
import { Navigate } from 'react-router-dom'

const ProtectedRoute = ({ isLoggedIn, children }) => {
  if (!isLoggedIn) return <Navigate to="/login" />
  return children
}

// Usage in App.jsx
<Route
  path="/dashboard"
  element={
    <ProtectedRoute isLoggedIn={true}>
      <Dashboard />
    </ProtectedRoute>
  }
/>
```

* Redirects user if they are not logged in.

---

## **11. Tips**

* Always use `Link` or `NavLink` for navigation.
* Use `NavLink` for active class styling:

```jsx
<NavLink
  to="/about"
  className={({ isActive }) => (isActive ? 'text-red-500' : '')}
>
  About
</NavLink>
```

* Nested routes + `Outlet` = powerful layouts.
* `useParams`, `useNavigate`, and `useLocation` are essential hooks.

---
