# Ex04 Simple Calculator - React Project
## Date: 07-12-2026
## Name : Sudhishna P
## Reg No : 212224040336

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
App.js
```
import React, { useState } from "react";
import "./App.css";

function App() {
  const [input, setInput] = useState("");

  const handleClick = (value) => {
    setInput(input + value);
  };

  const clearInput = () => {
    setInput("");
  };

  const calculateResult = () => {
    try {
      setInput(eval(input).toString());
    } catch {
      setInput("Error");
   }
  };

  return (
    <div className="calculator">
      <h1>React Calculator</h1>

      <input
        type="text"
        value={input}
        readOnly
        className="display"
      />

      <div className="buttons">
        <button onClick={clearInput}>C</button>
        <button onClick={() => handleClick("/")}>/</button>
        <button onClick={() => handleClick("*")}>*</button>
        <button onClick={() => handleClick("-")}>-</button>

        <button onClick={() => handleClick("7")}>7</button>
        <button onClick={() => handleClick("8")}>8</button>
 <button onClick={() => handleClick("9")}>9</button>
        <button onClick={() => handleClick("+")}>+</button>

        <button onClick={() => handleClick("4")}>4</button>
        <button onClick={() => handleClick("5")}>5</button>
        <button onClick={() => handleClick("6")}>6</button>
        <button onClick={() => handleClick("1")}>1</button>

        <button onClick={() => handleClick("2")}>2</button>
        <button onClick={() => handleClick("3")}>3</button>
        <button onClick={() => handleClick("0")}>0</button>

        <button className="equal" onClick={calculateResult}>
          =
        </button>
      </div>
    </div>
  );
}

export default App;
```
App.css
```
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f4f4;
}

.calculator {
  width: 300px;
  margin: 50px auto;
  padding: 20px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.2);
  text-align: center;
}

.display {
  width: 100%;
  height: 50px;
  margin-bottom: 15px;
  font-size: 24px;
  text-align: right;
 padding-right: 10px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  padding: 15px;
  font-size: 20px;
  border: none;
  background: #3498db;
  color: white;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: #2980b9;
}
.equal {
  grid-column: span 4;
  background: #27ae60;
}

.equal:hover {
  background: #1e8449;
}
```
Index.js
```
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```


## OUTPUT

<img width="1676" height="892" alt="Screenshot 2026-12-07 222104" src="https://github.com/user-attachments/assets/606ae2fe-67a0-4664-9ec8-b3158bc91bcb" />
<img width="1775" height="942" alt="Screenshot 2026-12-07 222209" src="https://github.com/user-attachments/assets/7af521bd-fb82-4ed8-929a-973c3284482c" />


## RESULT
The program for developing a simple calculator in React.js is executed successfully.
