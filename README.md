# ReactJs
A comprehensive guide/cheatsheet to learning reactjs
# ReactJS Complete Learning Guide & Cheatsheet

## Table of Contents
- [Getting Started](#getting-started)
- [Core Concepts](#core-concepts)
- [Components](#components)
- [JSX](#jsx)
- [Props](#props)
- [State](#state)
- [Event Handling](#event-handling)
- [Conditional Rendering](#conditional-rendering)
- [Lists and Keys](#lists-and-keys)
- [Hooks](#hooks)
- [Effect Hook](#effect-hook)
- [Context API](#context-api)
- [Forms](#forms)
- [Lifecycle Methods](#lifecycle-methods)
- [Error Boundaries](#error-boundaries)
- [Performance Optimization](#performance-optimization)
- [Testing](#testing)
- [Best Practices](#best-practices)
- [Common Patterns](#common-patterns)
- [Resources](#resources)

## Getting Started

### Installation
```bash
# Create React App (recommended for beginners)
npx create-react-app my-app
cd my-app
npm start

# With Vite (faster alternative)
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

### Basic Project Structure
```
src/
  components/
  hooks/
  context/
  utils/
  App.js
  index.js
```

## Core Concepts

### What is React?
React is a JavaScript library for building user interfaces, particularly web applications. It uses a component-based architecture and a virtual DOM for efficient updates.

### Key Features
- **Component-Based**: Build encapsulated components that manage their own state
- **Virtual DOM**: Efficient updates and rendering
- **Unidirectional Data Flow**: Data flows down, events flow up
- **JSX**: JavaScript syntax extension for writing HTML-like code

## Components

### Functional Components (Recommended)
```jsx
// Basic functional component
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// Arrow function component
const Welcome = (props) => {
  return <h1>Hello, {props.name}!</h1>;
};

// Component with destructured props
const Welcome = ({ name }) => {
  return <h1>Hello, {name}!</h1>;
};
```

### Class Components (Legacy)
```jsx
import React, { Component } from 'react';

class Welcome extends Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

### Component Export/Import
```jsx
// Export
export default Welcome;
export { Welcome };

// Import
import Welcome from './Welcome';
import { Welcome } from './Welcome';
```

## JSX

### Basic JSX Rules
```jsx
// Must return a single parent element
return (
  <div>
    <h1>Title</h1>
    <p>Content</p>
  </div>
);

// Use React.Fragment or <> </> for multiple elements without wrapper
return (
  <>
    <h1>Title</h1>
    <p>Content</p>
  </>
);

// JavaScript expressions in curly braces
const name = "John";
return <h1>Hello, {name}!</h1>;

// Attributes use camelCase
return <div className="container" onClick={handleClick}></div>;
```

### JSX vs HTML Differences
```jsx
// className instead of class
<div className="container">

// htmlFor instead of for
<label htmlFor="input-id">

// Self-closing tags require /
<img src="image.jpg" alt="description" />
<input type="text" />

// Style as object
<div style={{ color: 'red', fontSize: '16px' }}>
```

## Props

### Passing Props
```jsx
// Parent component
function App() {
  return <Welcome name="John" age={30} isActive={true} />;
}

// Child component
function Welcome(props) {
  return (
    <div>
      <h1>Hello, {props.name}!</h1>
      <p>Age: {props.age}</p>
      <p>Status: {props.isActive ? 'Active' : 'Inactive'}</p>
    </div>
  );
}
```

### Props Destructuring
```jsx
// Destructure in parameters
function Welcome({ name, age, isActive }) {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Age: {age}</p>
      <p>Status: {isActive ? 'Active' : 'Inactive'}</p>
    </div>
  );
}

// Destructure in function body
function Welcome(props) {
  const { name, age, isActive } = props;
  return <div>...</div>;
}
```

### Default Props
```jsx
// Using defaultProps (older method)
Welcome.defaultProps = {
  name: 'Guest',
  age: 0
};

// Using default parameters (modern)
function Welcome({ name = 'Guest', age = 0 }) {
  return <h1>Hello, {name}!</h1>;
}
```

### Props Children
```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

// Usage
<Card>
  <h2>Title</h2>
  <p>Content</p>
</Card>
```

## State

### useState Hook
```jsx
import React, { useState } from 'react';

function Counter() {
  // Declare state variable
  const [count, setCount] = useState(0);
  
  // Multiple state variables
  const [name, setName] = useState('');
  const [isVisible, setIsVisible] = useState(true);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(prev => prev - 1)}>Decrement</button>
    </div>
  );
}
```

### State with Objects
```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: '',
    email: '',
    age: 0
  });

  const updateUser = (field, value) => {
    setUser(prev => ({
      ...prev,
      [field]: value
    }));
  };

  return (
    <div>
      <input 
        value={user.name}
        onChange={(e) => updateUser('name', e.target.value)}
        placeholder="Name"
      />
      <input 
        value={user.email}
        onChange={(e) => updateUser('email', e.target.value)}
        placeholder="Email"
      />
    </div>
  );
}
```

### State with Arrays
```jsx
function TodoList() {
  const [todos, setTodos] = useState([]);

  const addTodo = (text) => {
    setTodos(prev => [...prev, { id: Date.now(), text, completed: false }]);
  };

  const removeTodo = (id) => {
    setTodos(prev => prev.filter(todo => todo.id !== id));
  };

  const toggleTodo = (id) => {
    setTodos(prev => 
      prev.map(todo => 
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  return (
    <div>
      {todos.map(todo => (
        <div key={todo.id}>
          <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
            {todo.text}
          </span>
          <button onClick={() => toggleTodo(todo.id)}>Toggle</button>
          <button onClick={() => removeTodo(todo.id)}>Remove</button>
        </div>
      ))}
    </div>
  );
}
```

## Event Handling

### Basic Event Handling
```jsx
function Button() {
  const handleClick = (e) => {
    e.preventDefault();
    console.log('Button clicked!');
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Form submitted!');
  };

  return (
    <div>
      <button onClick={handleClick}>Click Me</button>
      <button onClick={() => console.log('Inline handler')}>Inline</button>
      <form onSubmit={handleSubmit}>
        <input type="text" />
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
```

### Event with Parameters
```jsx
function ItemList() {
  const items = ['Apple', 'Banana', 'Orange'];

  const handleItemClick = (item, index) => {
    console.log(`Clicked ${item} at index ${index}`);
  };

  return (
    <div>
      {items.map((item, index) => (
        <button 
          key={index}
          onClick={() => handleItemClick(item, index)}
        >
          {item}
        </button>
      ))}
    </div>
  );
}
```

## Conditional Rendering

### If-Else with Ternary Operator
```jsx
function UserGreeting({ isLoggedIn, username }) {
  return (
    <div>
      {isLoggedIn ? (
        <h1>Welcome back, {username}!</h1>
      ) : (
        <h1>Please log in.</h1>
      )}
    </div>
  );
}
```

### Logical AND Operator
```jsx
function Notification({ hasNotifications, count }) {
  return (
    <div>
      {hasNotifications && <p>You have {count} new notifications</p>}
      {count > 0 && <button>Mark all as read</button>}
    </div>
  );
}
```

### Switch-like Rendering
```jsx
function StatusIndicator({ status }) {
  const renderStatus = () => {
    switch(status) {
      case 'loading':
        return <div>Loading...</div>;
      case 'success':
        return <div>✅ Success!</div>;
      case 'error':
        return <div>❌ Error occurred</div>;
      default:
        return <div>Unknown status</div>;
    }
  };

  return <div>{renderStatus()}</div>;
}
```

## Lists and Keys

### Rendering Lists
```jsx
function UserList() {
  const users = [
    { id: 1, name: 'John', email: 'john@email.com' },
    { id: 2, name: 'Jane', email: 'jane@email.com' },
    { id: 3, name: 'Bob', email: 'bob@email.com' }
  ];

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          <strong>{user.name}</strong> - {user.email}
        </li>
      ))}
    </ul>
  );
}
```

### Keys Best Practices
```jsx
// ✅ Good: Use unique, stable IDs
{items.map(item => <Item key={item.id} data={item} />)}

// ⚠️ Acceptable: Use index only if list never changes
{items.map((item, index) => <Item key={index} data={item} />)}

// ❌ Bad: Don't use random values
{items.map(item => <Item key={Math.random()} data={item} />)}
```

## Hooks

### Built-in Hooks Overview
```jsx
import React, { 
  useState,        // State management
  useEffect,       // Side effects
  useContext,      // Context consumption
  useReducer,      // Complex state management
  useCallback,     // Memoized callbacks
  useMemo,         // Memoized values
  useRef,          // DOM references
  useImperativeHandle, // Customize ref exposure
  useLayoutEffect, // Synchronous effects
  useDebugValue    // DevTools debugging
} from 'react';
```

### useRef Hook
```jsx
function FocusInput() {
  const inputRef = useRef(null);

  const focusInput = () => {
    inputRef.current.focus();
  };

  return (
    <div>
      <input ref={inputRef} type="text" />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}
```

### useReducer Hook
```jsx
const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return initialState;
    default:
      throw new Error();
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      Count: {state.count}
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

### Custom Hooks
```jsx
// Custom hook for localStorage
function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });

  const setValue = (value) => {
    try {
      setStoredValue(value);
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error(error);
    }
  };

  return [storedValue, setValue];
}

// Usage
function Settings() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  
  return (
    <div>
      <p>Current theme: {theme}</p>
      <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
        Toggle Theme
      </button>
    </div>
  );
}
```

## Effect Hook

### Basic useEffect
```jsx
import React, { useState, useEffect } from 'react';

function DataFetcher() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  // Effect runs after every render
  useEffect(() => {
    console.log('Component rendered');
  });

  // Effect runs only once (on mount)
  useEffect(() => {
    fetchData();
  }, []); // Empty dependency array

  // Effect runs when specific values change
  useEffect(() => {
    document.title = `Data: ${data ? data.length : 0} items`;
  }, [data]); // Runs when 'data' changes

  const fetchData = async () => {
    setLoading(true);
    try {
      const response = await fetch('https://api.example.com/data');
      const result = await response.json();
      setData(result);
    } catch (error) {
      console.error('Error fetching data:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      {loading ? <p>Loading...</p> : <p>Data loaded: {data?.length} items</p>}
    </div>
  );
}
```

### Cleanup in useEffect
```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);

    // Cleanup function
    return () => {
      clearInterval(interval);
    };
  }, []);

  return <div>Timer: {seconds} seconds</div>;
}
```

### Multiple Effects
```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [posts, setPosts] = useState([]);

  // Effect for fetching user data
  useEffect(() => {
    if (userId) {
      fetchUser(userId).then(setUser);
    }
  }, [userId]);

  // Effect for fetching user posts
  useEffect(() => {
    if (userId) {
      fetchUserPosts(userId).then(setPosts);
    }
  }, [userId]);

  // Effect for updating document title
  useEffect(() => {
    if (user) {
      document.title = `${user.name}'s Profile`;
    }
    
    return () => {
      document.title = 'My App';
    };
  }, [user]);

  return (
    <div>
      {user && <h1>{user.name}</h1>}
      {posts.map(post => <div key={post.id}>{post.title}</div>)}
    </div>
  );
}
```

## Context API

### Creating and Using Context
```jsx
import React, { createContext, useContext, useState } from 'react';

// Create Context
const ThemeContext = createContext();
const UserContext = createContext();

// Provider Component
function AppProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const [user, setUser] = useState(null);

  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      <UserContext.Provider value={{ user, setUser }}>
        {children}
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}

// Custom hooks for consuming context
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}

function useUser() {
  const context = useContext(UserContext);
  if (!context) {
    throw new Error('useUser must be used within UserProvider');
  }
  return context;
}

// Using Context in Components
function Header() {
  const { theme, toggleTheme } = useTheme();
  const { user } = useUser();

  return (
    <header style={{ 
      backgroundColor: theme === 'light' ? '#fff' : '#333',
      color: theme === 'light' ? '#333' : '#fff'
    }}>
      <h1>Welcome {user?.name || 'Guest'}</h1>
      <button onClick={toggleTheme}>
        Switch to {theme === 'light' ? 'dark' : 'light'} theme
      </button>
    </header>
  );
}

// App Component
function App() {
  return (
    <AppProvider>
      <div className="app">
        <Header />
        {/* Other components */}
      </div>
    </AppProvider>
  );
}
```

## Forms

### Controlled Components
```jsx
function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: '',
    category: 'general',
    subscribe: false
  });

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Form submitted:', formData);
    // Handle form submission
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="name">Name:</label>
        <input
          type="text"
          id="name"
          name="name"
          value={formData.name}
          onChange={handleChange}
          required
        />
      </div>

      <div>
        <label htmlFor="email">Email:</label>
        <input
          type="email"
          id="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          required
        />
      </div>

      <div>
        <label htmlFor="category">Category:</label>
        <select
          id="category"
          name="category"
          value={formData.category}
          onChange={handleChange}
        >
          <option value="general">General</option>
          <option value="support">Support</option>
          <option value="sales">Sales</option>
        </select>
      </div>

      <div>
        <label htmlFor="message">Message:</label>
        <textarea
          id="message"
          name="message"
          value={formData.message}
          onChange={handleChange}
          rows="4"
        />
      </div>

      <div>
        <label>
          <input
            type="checkbox"
            name="subscribe"
            checked={formData.subscribe}
            onChange={handleChange}
          />
          Subscribe to newsletter
        </label>
      </div>

      <button type="submit">Submit</button>
    </form>
  );
}
```

### Form Validation
```jsx
function SignupForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: ''
  });
  
  const [errors, setErrors] = useState({});

  const validateForm = () => {
    const newErrors = {};

    if (!formData.username.trim()) {
      newErrors.username = 'Username is required';
    } else if (formData.username.length < 3) {
      newErrors.username = 'Username must be at least 3 characters';
    }

    if (!formData.email.trim()) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(formData.email)) {
      newErrors.email = 'Email is invalid';
    }

    if (!formData.password) {
      newErrors.password = 'Password is required';
    } else if (formData.password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
    }

    if (formData.password !== formData.confirmPassword) {
      newErrors.confirmPassword = 'Passwords do not match';
    }

    return newErrors;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const validationErrors = validateForm();
    
    if (Object.keys(validationErrors).length === 0) {
      console.log('Form is valid:', formData);
      // Handle successful submission
      setErrors({});
    } else {
      setErrors(validationErrors);
    }
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
    
    // Clear error when user starts typing
    if (errors[name]) {
      setErrors(prev => ({ ...prev, [name]: '' }));
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input
          type="text"
          name="username"
          placeholder="Username"
          value={formData.username}
          onChange={handleChange}
        />
        {errors.username && <span className="error">{errors.username}</span>}
      </div>

      <div>
        <input
          type="email"
          name="email"
          placeholder="Email"
          value={formData.email}
          onChange={handleChange}
        />
        {errors.email && <span className="error">{errors.email}</span>}
      </div>

      <div>
        <input
          type="password"
          name="password"
          placeholder="Password"
          value={formData.password}
          onChange={handleChange}
        />
        {errors.password && <span className="error">{errors.password}</span>}
      </div>

      <div>
        <input
          type="password"
          name="confirmPassword"
          placeholder="Confirm Password"
          value={formData.confirmPassword}
          onChange={handleChange}
        />
        {errors.confirmPassword && <span className="error">{errors.confirmPassword}</span>}
      </div>

      <button type="submit">Sign Up</button>
    </form>
  );
}
```

## Lifecycle Methods

### Class Component Lifecycle
```jsx
class LifecycleDemo extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
    console.log('1. Constructor');
  }

  static getDerivedStateFromProps(props, state) {
    console.log('2. getDerivedStateFromProps');
    return null;
  }

  componentDidMount() {
    console.log('3. componentDidMount');
    // Perfect for API calls, subscriptions
  }

  shouldComponentUpdate(nextProps, nextState) {
    console.log('4. shouldComponentUpdate');
    return true; // or false to prevent re-render
  }

  getSnapshotBeforeUpdate(prevProps, prevState) {
    console.log('5. getSnapshotBeforeUpdate');
    return null;
  }

  componentDidUpdate(prevProps, prevState, snapshot) {
    console.log('6. componentDidUpdate');
    // Perfect for DOM updates after state changes
  }

  componentWillUnmount() {
    console.log('7. componentWillUnmount');
    // Cleanup: remove listeners, cancel requests
  }

  render() {
    console.log('Render');
    return (
      <div>
        <p>Count: {this.state.count}</p>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Increment
        </button>
      </div>
    );
  }
}
```

### Functional Component Lifecycle with Hooks
```jsx
function LifecycleWithHooks() {
  const [count, setCount] = useState(0);

  // componentDidMount equivalent
  useEffect(() => {
    console.log('Component mounted');
    
    return () => {
      console.log('Component will unmount');
    };
  }, []);

  // componentDidUpdate equivalent
  useEffect(() => {
    console.log('Component updated');
  });

  // componentDidUpdate with specific dependency
  useEffect(() => {
    console.log('Count changed:', count);
  }, [count]);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

## Error Boundaries

### Class Component Error Boundary
```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    // Update state so the next render will show the fallback UI
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    // Log error to error reporting service
    console.error('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h2>Something went wrong.</h2>
          <p>We apologize for the inconvenience.</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// Usage
function App() {
  return (
    <ErrorBoundary>
      <Header />
      <MainContent />
      <Footer />
    </ErrorBoundary>
  );
}
```

## Performance Optimization

### React.memo
```jsx
// Prevent unnecessary re-renders
const ExpensiveComponent = React.memo(({ data, onUpdate }) => {
  console.log('ExpensiveComponent rendered');
  
  return (
    <div>
      {data.map(item => (
        <div key={item.id}>{item.name}</div>
      ))}
    </div>
  );
});

// With custom comparison
const OptimizedComponent = React.memo(({ user, posts }) => {
  return (
    <div>
      <h1>{user.name}</h1>
      {posts.map(post => <div key={post.id}>{post.title}</div>)}
    </div>
  );
}, (prevProps, nextProps) => {
  // Return true if props are equal (skip re-render)
  return prevProps.user.id === nextProps.user.id && 
         prevProps.posts.length === nextProps.posts.length;
});
```

### useCallback and useMemo
```jsx
function OptimizedParent({ items }) {
  const [count, setCount] = useState(0);
  const [filter, setFilter] = useState('');

  // Memoize expensive calculations
  const expensiveValue = useMemo(() => {
    return items.reduce((sum, item) => sum + item.value, 0);
  }, [items]);

  // Memoize filtered items
  const filteredItems = useMemo(() => {
    return items.filter(item => 
      item.name.toLowerCase().includes(filter.toLowerCase())
    );
  }, [items, filter]);

  // Memoize callback to prevent child re-renders
  const handleItemClick = useCallback((itemId) => {
    console.log('Item clicked:', itemId);
  }, []);

  const handleAddClick = useCallback(() => {
    setCount(prev => prev + 1);
  }, []);

  return (
    <div>
      <p>Count: {count}</p>
      <p>Total Value: {expensiveValue}</p>
      <input 
        value={filter}
        onChange={(e) => setFilter(e.target.value)}
        placeholder="Filter items..."
      />
      <button onClick={handleAddClick}>Add Count</button>
      
      <ItemList 
        items={filteredItems}
        onItemClick={handleItemClick}
      />
    </div>
  );
}

const ItemList = React.memo(({ items, onItemClick }) => {
  console.log('ItemList rendered');
  
  return (
    <div>
      {items.map(item => (
        <div 
          key={item.id}
          onClick={() => onItemClick(item.id)}
        >
          {item.name}
        </div>
      ))}
    </div>
  );
});
```

## Testing

### Jest and React Testing Library
```bash
npm install --save-dev @testing-library/react @testing-library/jest-dom
```

```jsx
// Button.test.js
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import '@testing-library/jest-dom';
import Button from './Button';

describe('Button Component', () => {
  test('renders button with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  test('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  test('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    expect(screen.getByText('Click me')).toBeDisabled();
  });
});

// Counter.test.js
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import Counter from './Counter';

describe('Counter Component', () => {
  test('starts with initial count of 0', () => {
    render(<Counter />);
    expect(screen.getByText('Count: 0')).toBeInTheDocument();
  });

  test('increments count when increment button is clicked', () => {
    render(<Counter />);
    
    fireEvent.click(screen.getByText('Increment'));
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
  });

  test('decrements count when decrement button is clicked', () => {
    render(<Counter />);
    
    fireEvent.click(screen.getByText('Increment'));
    fireEvent.click(screen.getByText('Decrement'));
    expect(screen.getByText('Count: 0')).toBeInTheDocument();
  });
});

// Testing with Context
import React from 'react';
import { render, screen } from '@testing-library/react';
import { ThemeProvider } from './ThemeContext';
import ThemedComponent from './ThemedComponent';

const renderWithTheme = (component, theme = 'light') => {
  return render(
    <ThemeProvider initialTheme={theme}>
      {component}
    </ThemeProvider>
  );
};

test('renders with light theme', () => {
  renderWithTheme(<ThemedComponent />);
  expect(screen.getByTestId('themed-div')).toHaveClass('light-theme');
});
```

## Best Practices

### Component Structure
```jsx
// ✅ Good component structure
import React, { useState, useEffect, useCallback } from 'react';
import PropTypes from 'prop-types';
import './UserCard.css';

const UserCard = ({ 
  user, 
  onEdit, 
  onDelete, 
  isEditable = true 
}) => {
  // State declarations
  const [isExpanded, setIsExpanded] = useState(false);
  const [loading, setLoading] = useState(false);

  // Effects
  useEffect(() => {
    // Component logic
  }, [user.id]);

  // Event handlers
  const handleToggleExpand = useCallback(() => {
    setIsExpanded(prev => !prev);
  }, []);

  const handleEdit = useCallback(() => {
    if (onEdit) {
      onEdit(user.id);
    }
  }, [onEdit, user.id]);

  // Render helpers
  const renderActions = () => {
    if (!isEditable) return null;
    
    return (
      <div className="user-card__actions">
        <button onClick={handleEdit}>Edit</button>
        <button onClick={() => onDelete(user.id)}>Delete</button>
      </div>
    );
  };

  // Early returns
  if (!user) {
    return <div>No user data</div>;
  }

  if (loading) {
    return <div>Loading...</div>;
  }

  // Main render
  return (
    <div className="user-card">
      <div className="user-card__header">
        <h3>{user.name}</h3>
        <button onClick={handleToggleExpand}>
          {isExpanded ? 'Collapse' : 'Expand'}
        </button>
      </div>
      
      {isExpanded && (
        <div className="user-card__content">
          <p>Email: {user.email}</p>
          <p>Role: {user.role}</p>
        </div>
      )}
      
      {renderActions()}
    </div>
  );
};

// PropTypes for type checking
UserCard.propTypes = {
  user: PropTypes.shape({
    id: PropTypes.string.isRequired,
    name: PropTypes.string.isRequired,
    email: PropTypes.string.isRequired,
    role: PropTypes.string
  }).isRequired,
  onEdit: PropTypes.func,
  onDelete: PropTypes.func.isRequired,
  isEditable: PropTypes.bool
};

export default UserCard;
```

### Folder Structure Best Practices
```
src/
├── components/           # Reusable UI components
│   ├── common/          # Shared components (Button, Input, Modal)
│   ├── layout/          # Layout components (Header, Footer, Sidebar)
│   └── forms/           # Form-specific components
├── pages/               # Page/route components
│   ├── Home/
│   ├── About/
│   └── Contact/
├── hooks/               # Custom hooks
│   ├── useApi.js
│   ├── useLocalStorage.js
│   └── useDebounce.js
├── context/             # Context providers
│   ├── AuthContext.js
│   ├── ThemeContext.js
│   └── AppContext.js
├── utils/               # Utility functions
│   ├── api.js
│   ├── helpers.js
│   └── constants.js
├── services/            # API and external services
├── styles/              # Global styles and themes
└── __tests__/           # Test files
```

### Naming Conventions
```jsx
// ✅ Component names: PascalCase
const UserProfile = () => { };
const NavigationMenu = () => { };

// ✅ Function names: camelCase
const handleSubmit = () => { };
const fetchUserData = () => { };

// ✅ Variable names: camelCase
const userName = 'John';
const isLoggedIn = true;

// ✅ Constants: UPPER_SNAKE_CASE
const API_BASE_URL = 'https://api.example.com';
const MAX_RETRY_ATTEMPTS = 3;

// ✅ Custom hooks: start with 'use'
const useApi = () => { };
const useLocalStorage = () => { };

// ✅ Event handlers: start with 'handle'
const handleClick = () => { };
const handleInputChange = () => { };

// ✅ Boolean variables: start with 'is', 'has', 'can', 'should'
const isVisible = true;
const hasPermission = false;
const canEdit = true;
const shouldRender = false;
```

## Common Patterns

### Higher-Order Components (HOC)
```jsx
// HOC for adding loading functionality
function withLoading(WrappedComponent) {
  return function WithLoadingComponent(props) {
    if (props.isLoading) {
      return <div>Loading...</div>;
    }
    return <WrappedComponent {...props} />;
  };
}

// Usage
const UserListWithLoading = withLoading(UserList);

function App() {
  const [users, setUsers] = useState([]);
  const [isLoading, setIsLoading] = useState(true);

  return (
    <UserListWithLoading 
      users={users} 
      isLoading={isLoading}
    />
  );
}
```

### Render Props Pattern
```jsx
// Mouse tracker component using render props
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMouseMove = (e) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };

    window.addEventListener('mousemove', handleMouseMove);
    return () => window.removeEventListener('mousemove', handleMouseMove);
  }, []);

  return render(position);
}

// Usage
function App() {
  return (
    <div>
      <MouseTracker
        render={({ x, y }) => (
          <h1>Mouse position: {x}, {y}</h1>
        )}
      />
    </div>
  );
}
```

### Compound Components Pattern
```jsx
// Tabs compound component
const TabsContext = createContext();

function Tabs({ children, defaultTab = 0 }) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

function TabList({ children }) {
  return <div className="tab-list">{children}</div>;
}

function Tab({ index, children }) {
  const { activeTab, setActiveTab } = useContext(TabsContext);
  const isActive = activeTab === index;

  return (
    <button
      className={`tab ${isActive ? 'active' : ''}`}
      onClick={() => setActiveTab(index)}
    >
      {children}
    </button>
  );
}

function TabPanels({ children }) {
  return <div className="tab-panels">{children}</div>;
}

function TabPanel({ index, children }) {
  const { activeTab } = useContext(TabsContext);
  
  if (activeTab !== index) return null;
  
  return <div className="tab-panel">{children}</div>;
}

// Compound component structure
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panels = TabPanels;
Tabs.Panel = TabPanel;

// Usage
function App() {
  return (
    <Tabs defaultTab={0}>
      <Tabs.List>
        <Tabs.Tab index={0}>Tab 1</Tabs.Tab>
        <Tabs.Tab index={1}>Tab 2</Tabs.Tab>
        <Tabs.Tab index={2}>Tab 3</Tabs.Tab>
      </Tabs.List>
      
      <Tabs.Panels>
        <Tabs.Panel index={0}>Content for Tab 1</Tabs.Panel>
        <Tabs.Panel index={1}>Content for Tab 2</Tabs.Panel>
        <Tabs.Panel index={2}>Content for Tab 3</Tabs.Panel>
      </Tabs.Panels>
    </Tabs>
  );
}
```

### Container/Presentational Pattern
```jsx
// Presentational component (UI only)
function UserListPresentation({ users, loading, error, onRefresh }) {
  if (loading) return <div>Loading users...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <div>
      <button onClick={onRefresh}>Refresh</button>
      <ul>
        {users.map(user => (
          <li key={user.id}>
            {user.name} - {user.email}
          </li>
        ))}
      </ul>
    </div>
  );
}

// Container component (logic)
function UserListContainer() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const fetchUsers = useCallback(async () => {
    setLoading(true);
    setError(null);
    
    try {
      const response = await fetch('/api/users');
      const userData = await response.json();
      setUsers(userData);
    } catch (err) {
      setError(err);
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    fetchUsers();
  }, [fetchUsers]);

  return (
    <UserListPresentation
      users={users}
      loading={loading}
      error={error}
      onRefresh={fetchUsers}
    />
  );
}
```

## Advanced Concepts

### Portal
```jsx
import ReactDOM from 'react-dom';

function Modal({ children, isOpen, onClose }) {
  if (!isOpen) return null;

  return ReactDOM.createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={e => e.stopPropagation()}>
        <button className="modal-close" onClick={onClose}>×</button>
        {children}
      </div>
    </div>,
    document.getElementById('modal-root')
  );
}

// Usage
function App() {
  const [isModalOpen, setIsModalOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsModalOpen(true)}>Open Modal</button>
      
      <Modal isOpen={isModalOpen} onClose={() => setIsModalOpen(false)}>
        <h2>Modal Content</h2>
        <p>This modal is rendered in a portal!</p>
      </Modal>
    </div>
  );
}
```

### Forward Refs
```jsx
// Forward ref to access child component's DOM element
const FancyInput = React.forwardRef((props, ref) => (
  <div className="fancy-input">
    <input ref={ref} {...props} />
    <span className="fancy-border"></span>
  </div>
));

function Parent() {
  const inputRef = useRef();

  const focusInput = () => {
    inputRef.current.focus();
  };

  return (
    <div>
      <FancyInput ref={inputRef} placeholder="Enter text..." />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}
```

### Lazy Loading and Suspense
```jsx
import React, { Suspense, lazy } from 'react';

// Lazy load components
const LazyComponent = lazy(() => import('./LazyComponent'));
const Dashboard = lazy(() => import('./pages/Dashboard'));

function App() {
  return (
    <div>
      <h1>My App</h1>
      
      <Suspense fallback={<div>Loading component...</div>}>
        <LazyComponent />
      </Suspense>
      
      <Suspense fallback={<div>Loading dashboard...</div>}>
        <Dashboard />
      </Suspense>
    </div>
  );
}

// Code splitting with dynamic imports
function DynamicImportExample() {
  const [component, setComponent] = useState(null);

  const loadComponent = async () => {
    const { default: DynamicComponent } = await import('./DynamicComponent');
    setComponent(<DynamicComponent />);
  };

  return (
    <div>
      <button onClick={loadComponent}>Load Component</button>
      {component}
    </div>
  );
}
```

## Performance Tips

### Optimization Checklist
```jsx
// 1. Use React.memo for components that receive same props
const ExpensiveChild = React.memo(({ data }) => {
  return <div>{/* expensive rendering */}</div>;
});

// 2. Use useCallback for event handlers passed to children
const Parent = () => {
  const handleClick = useCallback((id) => {
    // handle click
  }, []);

  return <Child onClick={handleClick} />;
};

// 3. Use useMemo for expensive calculations
const ExpensiveCalculation = ({ items }) => {
  const expensiveValue = useMemo(() => {
    return items.reduce((sum, item) => sum + item.value, 0);
  }, [items]);

  return <div>{expensiveValue}</div>;
};

// 4. Avoid creating objects/arrays in render
// ❌ Bad
function BadComponent() {
  return <Child items={[1, 2, 3]} style={{ color: 'red' }} />;
}

// ✅ Good
const ITEMS = [1, 2, 3];
const STYLE = { color: 'red' };

function GoodComponent() {
  return <Child items={ITEMS} style={STYLE} />;
}

// 5. Use keys properly in lists
// ❌ Bad
{items.map((item, index) => <Item key={index} data={item} />)}

// ✅ Good
{items.map(item => <Item key={item.id} data={item} />)}

// 6. Avoid inline functions in JSX
// ❌ Bad
<button onClick={() => handleClick(item.id)}>Click</button>

// ✅ Good
const handleButtonClick = useCallback(() => handleClick(item.id), [item.id]);
<button onClick={handleButtonClick}>Click</button>
```

## Debugging Tips

### React Developer Tools
```jsx
// Add display names for better debugging
const MyComponent = () => {
  return <div>Hello</div>;
};
MyComponent.displayName = 'MyComponent';

// Use React Developer Tools Profiler
// Add data-testid for easier element selection
function SearchableList({ items }) {
  return (
    <div data-testid="searchable-list">
      {items.map(item => (
        <div key={item.id} data-testid={`item-${item.id}`}>
          {item.name}
        </div>
      ))}
    </div>
  );
}

// Console logging in development
const DebugComponent = ({ data }) => {
  if (process.env.NODE_ENV === 'development') {
    console.log('Component rendered with data:', data);
  }

  return <div>{data.title}</div>;
};
```

### Common Debugging Patterns
```jsx
// 1. Log render cycles
function DebuggingComponent({ prop1, prop2 }) {
  console.log('Rendering with:', { prop1, prop2 });

  useEffect(() => {
    console.log('Component mounted');
    return () => console.log('Component unmounting');
  }, []);

  useEffect(() => {
    console.log('prop1 changed:', prop1);
  }, [prop1]);

  return <div>Content</div>;
}

// 2. Custom debugging hook
function useDebugValue(value, label) {
  React.useDebugValue(value, (val) => `${label}: ${JSON.stringify(val)}`);
  
  useEffect(() => {
    console.log(`${label} changed:`, value);
  }, [value, label]);

  return value;
}

// Usage
function MyComponent({ userId }) {
  const debugUserId = useDebugValue(userId, 'User ID');
  
  return <div>User: {debugUserId}</div>;
}
```

## Resources

### Official Documentation
- [React Official Documentation](https://react.dev/)
- [React Tutorial](https://react.dev/learn)
- [React API Reference](https://react.dev/reference/react)

### Essential Libraries
```bash
# Routing
npm install react-router-dom

# State Management
npm install redux @reduxjs/toolkit react-redux
npm install zustand
npm install jotai

# UI Libraries
npm install @mui/material @emotion/react @emotion/styled
npm install antd
npm install chakra-ui

# Forms
npm install react-hook-form
npm install formik yup

# HTTP Requests
npm install axios
npm install react-query

# Testing
npm install --save-dev @testing-library/react @testing-library/jest-dom
npm install --save-dev jest

# Development Tools
npm install --save-dev eslint-plugin-react
npm install --save-dev prettier
```

### Learning Path
1. **Basics** (Week 1-2)
   - Components and JSX
   - Props and State
   - Event Handling
   - Conditional Rendering

2. **Intermediate** (Week 3-4)
   - Hooks (useState, useEffect, useContext)
   - Forms and Validation
   - API Integration
   - Context API

3. **Advanced** (Week 5-6)
   - Performance Optimization
   - Custom Hooks
   - Advanced Patterns
   - Testing

4. **Ecosystem** (Week 7-8)
   - React Router
   - State Management (Redux/Zustand)
   - UI Libraries
   - Build Tools

### Practice Projects
1. **Todo App** - State management, forms, local storage
2. **Weather App** - API calls, conditional rendering
3. **E-commerce Site** - Routing, context, complex state
4. **Chat Application** - Real-time updates, WebSockets
5. **Dashboard** - Data visualization, performance optimization

### Community Resources
- [React Community on Discord](https://discord.gg/react)
- [r/reactjs on Reddit](https://reddit.com/r/reactjs)
- [Stack Overflow React Tag](https://stackoverflow.com/questions/tagged/reactjs)
- [React Newsletter](https://reactnewsletter.com/)

### Useful VS Code Extensions
- ES7+ React/Redux/React-Native snippets
- React Developer Tools
- Prettier
- ESLint
- Auto Rename Tag
- Bracket Pair Colorizer

---

## Quick Reference Commands

```bash
# Create new React app
npx create-react-app my-app

# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Install common dependencies
npm install react-router-dom axios
```

Remember: Practice building projects, read the official documentation, and don't try to learn everything at once. Focus on understanding the fundamentals before moving to advanced topics!
