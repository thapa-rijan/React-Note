

**JSX** stands for **JavaScript XML**.  
It is a **syntax extension of JavaScript** used mainly with **React** to describe what the UI should look like.

JSX allows you to write **HTML-like code inside JavaScript**, making UI code easier to read, write, and maintain.

`const element = <h1>Hello, World!</h1>;`

 This looks like HTML, but it is actually **JSX**, and it gets converted into JavaScript.

## Why JSX is Used in React

### 1. Readable & Declarative UI

Without JSX, React code can be verbose:

```jsx
const element = React.createElement(
  "h1",
  { className: "title" },
  "Hello, World!"
);

```
With JSX:

```jsx
const element = <h1 className="title">Hello, World!</h1>;
```

 JSX is cleaner, shorter, and more readable.

### 2. Combines Logic and UI

JSX allows you to mix **JavaScript logic** and **UI markup**:

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

```

You can use `{}` to include **JavaScript expressions** inside JSX.

### 3. Safer Code

JSX automatically escapes values to prevent **XSS attacks**:

```jsx
const userInput = "<script>alert('hack')</script>";
<h1>{userInput}</h1>

```

The script will be displayed as text, not executed.

### 4. JSX is Compiled to JavaScript

Browsers **do not understand JSX**.  
Babel converts JSX into `React.createElement()` calls.

`const element = <h1>Hello</h1>;`

Compiles to:

```jsx
const element = React.createElement("h1", null, "Hello")
```

> JSX is just **syntactic sugar**.

---

### 5. Supports JavaScript Expressions

You can use:

- Variables
    
- Functions
    
- Conditions
    
- Loops (with `.map()`)
    

```jsx
const age = 20; return <p>You are {age} years old</p>;
```

Conditional Rendering:

```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
```

---

### 6. Component Reusability

JSX helps create **reusable UI components**:

```jsx
function Button({ text }) {
  return <button>{text}</button>;
}

```

Usage:

```jsx
<Button text="Login" />
<Button text="Register" />

```

---

### 7. JSX vs HTML

|HTML|JSX|
|---|---|
|`class`|`className`|
|`for`|`htmlFor`|
|lowercase tags|Components start with Capital letters|
|attributes are strings|attributes can be JS expressions|

Example:

```jsx
<input type="text" disabled={true} />
```


## When Should You Use JSX?

-  Almost always in React projects
    
-  Recommended by React team
    
-  Improves developer productivity
    
-  Not mandatory (you can use `createElement`, but not practical)
    

## Summary

- JSX is **HTML-like syntax in JavaScript**
    
- Makes React UI **simple & readable**
    
- Combines **logic + UI**
    
- Compiled to `React.createElement()`
    
- Safer and maintainable
    
- Widely used in React applications

# JSX & React Interview Questions

## 1. What is JSX in React?

<details> <summary>Answer</summary> JSX stands for **JavaScript XML**. It is a syntax extension that allows writing **HTML-like code inside JavaScript**. JSX is used in React to define the **UI structure**. It is compiled by Babel into `React.createElement()` calls. </details>

---

## 2. Why do we use JSX?

<details> <summary>Answer</summary> - Makes UI code **readable and declarative** - Combines **logic and UI** - Safer, automatically escapes values - Supports **JavaScript expressions** inside HTML-like markup - Enables **reusable components** </details>

---

## 3. Can browsers understand JSX directly?

<details> <summary>Answer</summary> No. Browsers cannot understand JSX directly. JSX is compiled into **JavaScript** using tools like **Babel**, which converts it into `React.createElement()` calls. </details>

---

## 4. What are the differences between JSX and HTML?

<details> <summary>Answer</summary> | HTML | JSX | | ---- | --- | | `class` | `className` | | `for` | `htmlFor` | | Lowercase tags | Components start with Capital letters | | Attributes are strings | Attributes can be JS expressions | </details>

---

## 5. How can you use JavaScript expressions in JSX?

<details> <summary>Answer</summary> Use **curly braces `{}`** to include JavaScript expressions inside JSX:

`const name = "Rijan"; <p>Hello, {name}</p>`

You can also use conditions and functions:

`{isLoggedIn ? <Dashboard /> : <Login />}`

</details>

---

## 6. Is JSX mandatory in React?

<details> <summary>Answer</summary> No. You can write React code without JSX using `React.createElement()`, but JSX is **preferred** because it is cleaner, readable, and easier to maintain. </details>

---

## 7. Can JSX contain multiple elements?

<details> <summary>Answer</summary> JSX must return **a single parent element**. Use a **div** or **React.Fragment** to wrap multiple elements:

`return (   <React.Fragment>     <h1>Hello</h1>     <p>Welcome!</p>   </React.Fragment> );`

or shorthand:

`return (   <>     <h1>Hello</h1>     <p>Welcome!</p>   </> );`

</details>

---

## 8. How does JSX prevent XSS attacks?

<details> <summary>Answer</summary> JSX **escapes values automatically**. If a user inputs a script:

`const input = "<script>alert('hack')</script>"; <p>{input}</p>`

It will be displayed as text, **not executed**.

</details>

---

## 9. What is the difference between a Component and JSX?

<details> <summary>Answer</summary> - **JSX**: Syntax to describe UI - **Component**: Reusable function or class that returns JSX

Example:

`function Button() {   return <button>Click Me</button>; // JSX inside component }`

</details>

---

## 10. Can JSX contain loops?

<details> <summary>Answer</summary> JSX **cannot have traditional for loops inside return**, but you can use **array methods** like `.map()`:

`const items = ["Apple", "Banana"]; <ul>   {items.map(item => <li key={item}>{item}</li>)} </ul>`

</details>