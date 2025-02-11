I'll provide a structured learning guide covering **Modern JavaScript Features** and **React Basics** with explanations and examples.  

---

## **Topic 1: Modern JavaScript Features**

### **1. Variables (`let`, `const`)**
- `let`: Used for variables that **can be reassigned**.
- `const`: Used for variables that **cannot be reassigned** (constant values).

🔹 Example:  
```js
let name = "Alice";
name = "Bob";  // Works fine

const age = 25;
age = 30;  // ❌ Error: Assignment to constant variable
```

---

### **2. Arrow Functions (`=>`)**
Arrow functions provide a **shorter syntax** for writing functions and automatically bind `this`.

🔹 Example:
```js
// Regular function
function greet(name) {
  return `Hello, ${name}!`;
}

// Arrow function
const greet = (name) => `Hello, ${name}!`;

console.log(greet("Alice"));  // Output: Hello, Alice!
```

---

### **3. Template Literals (`` ` ` ``)**
- Allow **multi-line strings** and **string interpolation** using `${}`.

🔹 Example:
```js
const name = "Alice";
const greeting = `Hello, ${name}!`;  
console.log(greeting);  // Output: Hello, Alice!
```

---

### **4. Destructuring**
- Extract values from arrays and objects **easily**.

🔹 Example (Array Destructuring):
```js
const numbers = [1, 2, 3];
const [first, second] = numbers;
console.log(first, second);  // Output: 1 2
```

🔹 Example (Object Destructuring):
```js
const person = { name: "Alice", age: 25 };
const { name, age } = person;
console.log(name, age);  // Output: Alice 25
```

---

### **5. Promises & Async/Await**
- **Promises** handle asynchronous operations.
- **`async/await`** simplifies promise handling.

🔹 Example (Using Promises):
```js
const fetchData = () => {
  return new Promise((resolve) => {
    setTimeout(() => resolve("Data received"), 2000);
  });
};

fetchData().then((data) => console.log(data));
```

🔹 Example (Using `async/await`):
```js
const fetchData = async () => {
  const data = await fetchData();
  console.log(data);
};
fetchData();
```

---

### **6. Array Methods (`map`, `filter`, `reduce`)**
These methods help manipulate arrays effectively.

🔹 **`map`** - Transforms each array element:
```js
const numbers = [1, 2, 3];
const squared = numbers.map(num => num * num);
console.log(squared);  // Output: [1, 4, 9]
```

🔹 **`filter`** - Returns elements that match a condition:
```js
const ages = [15, 22, 30, 12];
const adults = ages.filter(age => age >= 18);
console.log(adults);  // Output: [22, 30]
```

🔹 **`reduce`** - Accumulates values into a single output:
```js
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum);  // Output: 10
```

---
To install React in a Vite project, follow these steps:

Here is a step-by-step procedure to install React using Vite:  

---

### **Step 1: Install Node.js**  
Before installing Vite, ensure you have Node.js installed on your system.  

#### **Check if Node.js is installed**  
Open your terminal and run:  
```sh
node -v
```
If Node.js is installed, you will see the version number. If not, download and install it from [[Node.js official website](https://nodejs.org/)](https://nodejs.org/).

---

### **Step 2: Create a React Project with Vite**  

1. Open a terminal and navigate to the folder where you want to create your React project.  
   ```sh
   cd path/to/your/directory
   ```
   
2. Run the following command to create a new React project using Vite:  
   ```sh
   npm create vite@latest my-react-app
   ```
   - Replace `my-react-app` with your preferred project name.  
   - If prompted, confirm the installation by pressing `y`.  

3. Vite will ask you to select a framework. Choose `React` by using the arrow keys and pressing `Enter`.  

4. Next, select a variant:  
   - Choose `JavaScript` (if you want plain JS).  
   - Choose `TypeScript` (if you want TypeScript support).  
   Use arrow keys to navigate and press `Enter`.  

---

### **Step 3: Navigate to the Project Folder**  
After the project is created, move into the project directory:  
```sh
cd my-react-app
```

---

### **Step 4: Install Dependencies**  
Run the following command to install the necessary dependencies:  
```sh
npm install
```

---

### **Step 5: Start the Development Server**  
Run the command below to start the Vite development server:  
```sh
npm run dev
```
After running this command, Vite will provide a local development server URL, such as:  
```
Local: http://localhost:5173/
```
Open the link in your browser to view your React app.

---

### **Step 6: Open the Project in a Code Editor**  
If you are using VS Code, you can open the project by running:  
```sh
code .
```

---

### **Step 7: Modify the App**  
- Open `src/App.jsx` (or `src/App.tsx` if you selected TypeScript).  
- Modify the file to test if your changes appear on the browser.  

---
