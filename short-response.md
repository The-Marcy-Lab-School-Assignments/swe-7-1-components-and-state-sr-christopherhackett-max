# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

A React component is a JavaScript function that returns UI. JSX is the HTML like syntax used inside that function. It compiles to plain JS before the browser sees it. Unlike HTML, JSX uses camelCase attributes (e.g. className) and lets you embed JS expressions with curly braces.

```jsx
const Greeting = ({ name }) => <h1>Hello, {name}!</h1>;
```

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

Browsers only understand plain HTML, CSS, and JS, they can't parse JSX syntax. A compilation process turns .jsx files into regular JS before deployment. Compiling just means translating one form of code into another the browser can run. Vite also provides a fast dev server with hot module replacement so changes appear instantly.

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

`useState` returns an array with two things: the current state value and a setter function. You use the value in JSX to render data (`<p>{count}</p>`) and call the setter to update it (`setCount(count + 1)`). Calling the setter tells React state has changed and triggers a re-render.



## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

"Lifting state up" means moving state to the nearest common parent so multiple children can share it. It's necessary when siblings need the same data. For example, if both a `FilterBar` and a `ProductList` need a search term, the term should live in their shared parent and be passed down as props.

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(['apples', 'bananas']);

  const addItem = () => {
    items.push('cherries');
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => <li key={i}>{item}</li>)}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**

`items.push()` mutates the existing array in place, so `setItems(items)` passes back the same reference React already has. React uses reference equality to detect changes. Seeing the same object, it skips the re-render.

```jsx
const addItem = () => {
  setItems([...items, 'cherries']);
};
```

The spread creates a new array, giving React a new reference. It detects the change, re-renders, and the list updates on screen.
