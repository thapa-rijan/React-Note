
## What is Rendering an Element

Rendering an element means displaying a user interface element on the screen by converting code into visible content in the browser.

- In JavaScript, rendering means updating the DOM
    
- In React, rendering means describing UI using elements and letting React update the DOM
    

## Rendering Element using Plain JavaScript

### Description

In JavaScript, elements are rendered by creating DOM nodes and attaching them to the document.

### Example

```jsx
<!DOCTYPE html>
<html>
<body>
  <div id="root"></div>

  <script>
    const heading = document.createElement("h1");
    heading.textContent = "Hello, World!";

    document.getElementById("root").appendChild(heading);
  </script>
</body>
</html>

```

### Explanation

- createElement creates a new HTML element
    
- textContent adds text to the element
    
- appendChild renders the element to the page
    

---

## Rendering Element using innerHTML

### Description

innerHTML directly inserts HTML into the DOM.

### Example

```jsx
<div id="container"></div>

<script>
  document.getElementById("container").innerHTML =
    "<p>This content is rendered using innerHTML</p>";
</script>

```

### Limitations

- Replaces existing content
    
- Can cause security issues
    
- Not recommended for large applications


## Rendering Element in React

### Description

A React element is a JavaScript object that describes what should appear on the screen. React renders elements using ReactDOM.


### Example without JSX

```jsx
<!DOCTYPE html>
<html>
<body>
  <div id="root"></div>

  <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>

  <script>
    const element = React.createElement(
      "h1",
      null,
      "Hello from React"
    );

    const root = ReactDOM.createRoot(document.getElementById("root"));
    root.render(element);
  </script>
</body>
</html>

```

### Explanation

- React.createElement creates a React element
    
- createRoot initializes rendering
    
- render displays the element on the screen
    

---

## Rendering Element using JSX

### Description

JSX is a syntax extension that makes React code easier to read and write.

### Example

```jsx
const element = <h1>Welcome to React Rendering</h1>;

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(element);

```

## Re-rendering an Element

### Description

React updates the UI when data changes. Re-rendering happens automatically.

### Example

```jsx
function Clock() {
  const time = new Date().toLocaleTimeString();
  return <h2>Current Time: {time}</h2>;
}

setInterval(() => {
  const root = ReactDOM.createRoot(document.getElementById("root"));
  root.render(<Clock />);
}, 1000);

```

### Explanation

- The component is rendered every second
    
- Only changed parts of the UI are updated
    

##  Example: Rendering User Information

```jsx
const user = {
  name: "Rijan Thapa",
  role: "Frontend Developer"
};

const element = (
  <div>
    <h1>{user.name}</h1>
    <p>{user.role}</p>
  </div>
);

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(element);

```