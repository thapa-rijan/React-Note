React is a JavaScript library for building user interfaces, especially for single-page applications. It follows a component-based architecture, which allows us to break the UI into reusable and maintainable components.

React is suitable for large-scale applications because it manages UI efficiently using the virtual DOM, helps avoid unnecessary re-renders, and makes state and side-effect management predictable using hooks like useState and useEffect.

### Key points about React:

-  **Component-based**: UI is built using reusable components
-  **Fast rendering**: Uses a **Virtual DOM** to update only what changes
-  **Declarative**: You describe _what_ the UI should look like, React handles _how_
- 📦 **State & Props**: Manages dynamic data and communication between components
-  **Created by Meta (Facebook)**

### Example:

`function Welcome()
		{   return <h1>Hello, React!</h1>; }

## Create a React App  using react vite
##  Step 1: Create React App with Vite

Run this in your terminal:

`npm create vite@latest my-react-app`
## Step 2: Choose options

You’ll be prompted to select:

`✔ Select a framework: React ✔ Select a variant: JavaScript (or TypeScript)`

##  Step 3: Go to project folder

`cd my-react-app`
## Step 4: Install dependencies

`npm install`
##  Step 5: Start development server

`npm run dev`

 Open browser and go to:

`http://localhost:5173`

## 🔹 `main.jsx`
```import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

##  `App.jsx`
```
function App() {
  return <h1>Hello React with Vite ⚡</h1>;
}

export default App;


```
##  Why Vite?

- Super fast startup
    
-  Instant HMR
    
-  Smaller bundle
    
-  Best choice for modern React apps