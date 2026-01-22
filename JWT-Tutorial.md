Below is a **simple English**, step-by-step explanation. I’ll avoid hard words and keep it practical.
Example will use **Node.js + Express**, because that’s where JWT + cookies are very common.

---

## 1. What is a JWT token? (very simple)

A **JWT (JSON Web Token)** is just a **long secret string**.

It contains:

* who the user is (user id, email, etc.)
* a signature so nobody can change it

👉 Server gives this token to the user after login
👉 User sends it back on every request
👉 Server checks it to know **“is this user logged in?”**

---

## 2. What is a cookie?

A **cookie** is a small storage in the browser.

The browser:

* saves it automatically
* sends it automatically with every request to your server

---

## 3. What does `httpOnly` mean?

`httpOnly` cookie means:

* ❌ JavaScript **cannot read** the cookie
* ✅ Browser still sends it to the server

Why important?

* Protects from **XSS attacks** (hackers can’t steal token using JS)

👉 **JWT should always be in httpOnly cookie**

---

## 4. Flow (big picture)

1. User logs in with email & password
2. Server checks credentials
3. Server creates JWT
4. Server saves JWT in **httpOnly cookie**
5. Browser sends cookie on every request
6. Middleware checks JWT before allowing access

---

## 5. Install needed packages

```bash
npm install express jsonwebtoken cookie-parser
```

---

## 6. Create JWT token (login route)

```js
const express = require("express");
const jwt = require("jsonwebtoken");
const cookieParser = require("cookie-parser");

const app = express();
app.use(express.json());
app.use(cookieParser());

const SECRET_KEY = "mysecretkey"; // keep this secret
```

### Login route (create & save JWT)

```js
app.post("/login", (req, res) => {
  const { email, password } = req.body;

  // 1. Check user (fake example)
  if (email !== "test@gmail.com" || password !== "1234") {
    return res.status(401).json({ message: "Invalid login" });
  }

  // 2. Create JWT
  const token = jwt.sign(
    { email },          // data inside token
    SECRET_KEY,
    { expiresIn: "1h" } // token expiry
  );

  // 3. Save JWT in cookie
  res.cookie("token", token, {
    httpOnly: true, // cannot be accessed by JS
    secure: false,  // true in production (HTTPS)
    sameSite: "strict"
  });

  res.json({ message: "Login successful" });
});
```

---

## 7. Middleware to check JWT on every request

Middleware runs **before** the route.

```js
function authMiddleware(req, res, next) {
  // 1. Get token from cookie
  const token = req.cookies.token;

  if (!token) {
    return res.status(401).json({ message: "No token, access denied" });
  }

  try {
    // 2. Verify token
    const decoded = jwt.verify(token, SECRET_KEY);

    // 3. Save user data for next routes
    req.user = decoded;

    next(); // allow request
  } catch (err) {
    return res.status(401).json({ message: "Invalid token" });
  }
}
```

---

## 8. Protect routes using middleware

```js
app.get("/dashboard", authMiddleware, (req, res) => {
  res.json({
    message: "Welcome to dashboard",
    user: req.user
  });
});
```

👉 If token is missing or wrong → access denied
👉 If token is valid → route works

---

## 9. Logout (clear cookie)

```js
app.post("/logout", (req, res) => {
  res.clearCookie("token");
  res.json({ message: "Logged out" });
});
```

---

## 10. Simple recap (easy memory)

* JWT = proof that user is logged in
* Cookie = place to store JWT
* httpOnly = JS cannot steal token
* Middleware = guard at the door

### One line summary:

> **Create JWT on login → save in httpOnly cookie → check JWT in middleware on every request**


## What is JWT? (Basic idea)

**JWT (JSON Web Token)** is a **small locked message**.

The server gives it to the user after login.
The user sends it back on every request to prove:

👉 **“I am logged in”**

---

## JWT has ONLY 3 things inside

A JWT always has **3 parts**, separated by dots (`.`)

```
xxxxx.yyyyy.zzzzz
```

---

## 1️⃣ Header – “What type of token is this?”

Tells:

* this is a JWT
* what method is used to lock it

Example:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Think of it as:

> “This is a JWT and it is locked this way”

---

## 2️⃣ Payload – “User data”

Contains:

* user id
* email
* role
* expiry time

Example:

```json
{
  "id": 5,
  "email": "test@gmail.com"
}
```

⚠️ Important:

* Payload is **NOT secret**
* Anyone can read it
* **Do not store passwords**

Think of it as:

> “Who is this user?”

---

## 3️⃣ Signature – “Proof it was not changed”

This is the **lock** 🔒

Created using:

* Header
* Payload
* Secret key (only server knows)

Purpose:

* Prevents hacking
* If someone changes payload → signature breaks

Think of it as:

> “Only the server could have made this token”

---

## How JWT works (super simple flow)

1. User logs in
2. Server creates JWT
3. Server gives JWT to browser
4. Browser sends JWT with every request
5. Server checks JWT
6. If valid → allow access

---

## One-line memory trick 🧠

* **Header** → What token is this?
* **Payload** → Who is the user?
* **Signature** → Is it safe?

---

## Why JWT is useful?

* No need to store session in database
* Fast
* Works well with APIs
* Easy login check

---

## Very important rule ⚠️

> JWT is **not encryption**, it is **signed**

That means:

* Data is readable
* Data cannot be changed

