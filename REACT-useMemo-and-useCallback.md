
# 🧠 React Memoization: From Zero to Hero

This guide walks you through the evolution of a React component's rendering behavior, from no optimization to full memoization with `useCallback`.

---

## 📦 Setup

We have a `Parent` component with a counter and a `Child` component that simply logs when it renders.

---

## 🚶 Step 1: Without `React.memo`

### Code

**Child.js**
```jsx
function Child() {
  console.log("👶 Child rendered");
  return <div>I am a child</div>;
}
export default Child;
```

**Parent.js**
```jsx
import { useState } from "react";
import Child from "./Child";

function Parent() {
  const [count, setCount] = useState(0);
  console.log("🧑 Parent rendered");

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <Child />
    </div>
  );
}
export default Parent;
```

### Behavior

- Click the button → `count` changes → Parent re-renders.
- **Child always re-renders**, even though its props (none) haven't changed.

**Console:**
```
🧑 Parent rendered
👶 Child rendered
🧑 Parent rendered
👶 Child rendered
...
```

This is React's default: **when a parent renders, all its children render**.

---

## 🚶 Step 2: With `React.memo`

We wrap `Child` with `React.memo` to prevent unnecessary renders when props haven't changed.

### Code

**Child.js**
```jsx
import React from "react";

function Child() {
  console.log("👶 Child rendered");
  return <div>I am a child</div>;
}
export default React.memo(Child);
```

**Parent.js** (same as before)

### Behavior

- Click the button → Parent re-renders.
- `React.memo` checks props: no props passed → they are the same (empty object) → **Child does NOT re-render**.

**Console:**
```
🧑 Parent rendered
👶 Child rendered   (only once initially)
🧑 Parent rendered
🧑 Parent rendered  (Child never logs again)
```

✅ **Success!** Child renders only once.

---

## 🚶 Step 3: Adding a Function Prop Breaks Memo

Now we pass a simple inline function as a prop to `Child`. This is common for event handlers.

### Code

**Child.js** (memoized, but now accepts `onClick` prop)
```jsx
import React from "react";

function Child({ onClick }) {
  console.log("👶 Child rendered");
  return <button onClick={onClick}>Click me</button>;
}
export default React.memo(Child);
```

**Parent.js**
```jsx
import { useState } from "react";
import Child from "./Child";

function Parent() {
  const [count, setCount] = useState(0);
  console.log("🧑 Parent rendered");

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <Child onClick={() => console.log("child clicked")} />
    </div>
  );
}
export default Parent;
```

### Behavior

- Every time Parent renders, a **new function** is created for the `onClick` prop.
- Even though the function's code is identical, its **reference changes**.
- `React.memo` sees that the `onClick` prop is different → **Child re-renders again!**

**Console:**
```
🧑 Parent rendered
👶 Child rendered
🧑 Parent rendered
👶 Child rendered
...
```

😞 Back to square one: Child renders on every parent update.

---

## 🚀 Step 4: Fix with `useCallback`

We use `useCallback` to memoize the function, so it keeps the same reference across renders unless its dependencies change.

### Code

**Child.js** (same as step 3, still memoized)

**Parent.js**
```jsx
import { useState, useCallback } from "react";
import Child from "./Child";

function Parent() {
  const [count, setCount] = useState(0);
  console.log("🧑 Parent rendered");

  const handleClick = useCallback(() => {
    console.log("child clicked");
  }, []); // Empty array = function never changes

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <Child onClick={handleClick} />
    </div>
  );
}
export default Parent;
```

### Behavior

- `handleClick` is created once and the same reference is reused on every render.
- `React.memo` sees that the `onClick` prop hasn't changed → **Child does NOT re-render**.

**Console:**
```
🧑 Parent rendered
👶 Child rendered   (initial)
🧑 Parent rendered
🧑 Parent rendered  (Child never logs again)
```

🎉 **Victory!** Child renders only when truly necessary.

---

## 📊 Summary

| Step | Technique          | Child Re-renders on Parent Update? |
|------|--------------------|------------------------------------|
| 1    | No memo            | ✅ Yes (always)                    |
| 2    | `React.memo` (no props) | ❌ No                           |
| 3    | `React.memo` + inline function | ✅ Yes (function reference changes) |
| 4    | `React.memo` + `useCallback` | ❌ No                         |

---

## 🧠 Key Takeaways

- By default, React re-renders all children when a parent renders.
- `React.memo` stops re-renders if props are shallowly equal.
- Functions in JavaScript are compared by reference, not by content.
- Inline functions create a new reference on every render, breaking memoization.
- `useCallback` preserves a function's reference across renders, restoring memoization.

---
