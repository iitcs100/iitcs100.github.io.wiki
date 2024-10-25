# React Basics Guide

## 1. Functional Components
Functional components are the building blocks of a React application. They are JavaScript functions that return JSX (a mix of JavaScript and XML or HTML-like syntax) to render your user interface.

```tsx
function Greeting() {
  return <h1>Hello, world!</h1>;
}

export default Greeting;
```

Functional components are simple and easy to write. We often write functional components for each piece of the user interface, then combine them to make more complicated pages.

## 2. JSX
JSX stands for JavaScript XML. It allows you to write HTML-like syntax directly in your JavaScript, making it easy to describe the UI components.

```tsx
function UserCard({ name, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  );
}

export default UserCard;
```

JSX makes your code more readable and expressive by allowing you to create a structure similar to HTML. It's compiled down to JavaScript by a tool called Babel, making it compatible with browsers.

## 3. Lists
You can render lists in React using the `map()` method, which returns an array of JSX elements.

Each list item needs a `key` prop to uniquely identify it. This helps React efficiently update and render components when the list changes.

```tsx
function FruitList() {
  const fruits = ['Apple', 'Banana', 'Cherry'];
  return (
    <ul>
      {fruits.map((fruit, index) => (
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  );
}

export default FruitList;
```

## 4. Props
Props are used to pass data from one component to another. They make components more reusable.

Type aliases are used to indicate the type of each prop.

Props are passed as attributes to components and accessed using destructuring or `props` within the component.

```tsx
// Option A: Props destructuring style
function Welcome({ name }: { name: string }) {
  return <h1>Welcome, {name}!</h1>;
}

// Option B: Props accessing style
type WelcomeProps = { name: string }
function Welcome(props: WelcomeProps) {
  return <h1>Welcome, {props.name}!</h1>;
}

function App() {
  return <Welcome name="Alice" />;
}

export default App;
```

## 5. State
State is a way to manage data within a component that changes over time.

```tsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

export default Counter;
```

`useState` is a hook that lets you add state to functional components. It returns a state value and a function to update that state.

## 6. Lifecycle
Functional components use hooks to handle lifecycle events, like mounting, updating, and unmounting.

```tsx
import { useEffect } from 'react';

function Timer() {
  useEffect(() => {
    const timer = setInterval(() => {
      console.log('Tick');
    }, 1000);

    return () => clearInterval(timer); // Cleanup on unmount
  }, []);

  return <p>Check the console for timer ticks!</p>;
}

export default Timer;
```

`useEffect` runs code during specific lifecycle events, such as component mount or update. The cleanup function is used to avoid memory leaks when a component unmounts.

## 7. Hooks
React hooks are functions that let you use state and other React features in functional components.

- **`useState`**: Adds local state to a component.
- **`useEffect`**: Performs side effects in components.
- **`useContext`**: Accesses shared state using React Context.

Example:

```tsx
import { useState, useEffect } from 'react';

function Weather({ city }) {
  const [weather, setWeather] = useState('Loading...');

  useEffect(() => {
    fetch(`https://api.weather.com/${city}`)
      .then(response => response.json())
      .then(data => setWeather(data.description));
  }, [city]);

  return <p>Weather in {city}: {weather}</p>;
}

export default Weather;
```

## 8. Lifting State Up
To make components communicate, state can be lifted up to the nearest common ancestor.

```tsx
import { useState } from 'react';

function TemperatureInput({ temperature, onTemperatureChange }) {
  return (
    <input
      type="number"
      value={temperature}
      onChange={(e) => onTemperatureChange(e.target.value)}
    />
  );
}

function Calculator() {
  const [temperature, setTemperature] = useState('');

  return (
    <div>
      <TemperatureInput temperature={temperature} onTemperatureChange={setTemperature} />
      <p>The temperature is {temperature} degrees.</p>
    </div>
  );
}

export default Calculator;
```

Lifting state up helps components share data and remain in sync.

## 9. Data Fetching (TanStack React Query)
TanStack React Query helps manage server state in React applications.

```tsx
import { useQuery } from '@tanstack/react-query';

function FetchUser() {
  const { data, error, isLoading } = useQuery(['user'], () =>
    fetch('https://api.example.com/user').then(res => res.json())
  );

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;

  return <div>User: {data.name}</div>;
}

export default FetchUser;
```

React Query simplifies data fetching and management by providing hooks to handle loading, success, and error states.

## 10. Controlled Components
A controlled component is an input element whose value is controlled by React state.

```tsx
import { useState } from 'react';

function Form() {
  const [name, setName] = useState('');

  return (
    <form>
      <label>
        Name:
        <input
          type="text"
          value={name}
          onChange={(e) => setName(e.target.value)}
        />
      </label>
      <p>Your name is: {name}</p>
    </form>
  );
}

export default Form;
```

Controlled components help keep form input values synchronized with the component state, making form handling more predictable.

## 11. Context and Providers
React Context is used for managing global state that needs to be shared across components.

```tsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

function ThemeSwitcher() {
  const { theme, setTheme } = useContext(ThemeContext);
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Switch to {theme === 'light' ? 'dark' : 'light'} mode
    </button>
  );
}

function App() {
  return (
    <ThemeProvider>
      <ThemeSwitcher />
    </ThemeProvider>
  );
}

export default App;
```

Context helps avoid prop-drilling and makes it easier to share state across deeply nested components.

## 12. Routing (React Router DOM)
React Router DOM is used to add navigation to your React application.

```tsx
import { BrowserRouter as Router, Route, Switch, Link } from 'react-router-dom';

function Home() {
  return <h2>Home Page</h2>;
}

function About() {
  return <h2>About Page</h2>;
}

function App() {
  return (
    <Router>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      <Switch>
        <Route exact path="/" component={Home} />
        <Route path="/about" component={About} />
      </Switch>
    </Router>
  );
}

export default App;
```

React Router provides `Route`, `Link`, and `Switch` components to help navigate between different parts of your app seamlessly.
