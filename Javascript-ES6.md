

---

### **1. Variables (`let`, `const`)**
Variables in JavaScript allow us to store data. With ES6, we use `let` and `const` instead of the older `var`.

- **`let`**:  
  - Used for variables that will **change** later.  
  - Example: A counter in a loop.  
  - It is **block-scoped**: This means it only exists inside the `{}` where it's declared.

- **`const`**:  
  - Used for variables that will **not change** (constants).  
  - Example: A value like `pi = 3.14`.  
  - It is also **block-scoped**.  
  - You cannot reassign a `const`, but if it's an array or object, you can modify its contents.

**Code Example:**  
```javascript
// Using let
let score = 10;
console.log(score); // 10
score = 20; // Changing the value
console.log(score); // 20

// Using const
const pi = 3.14;
console.log(pi); // 3.14
// pi = 3.15; // Error: Assignment to constant variable

// const with arrays
const colors = ["red", "green"];
colors.push("blue"); // Allowed (modifying the array)
console.log(colors); // ["red", "green", "blue"]
```

---

### **2. Arrow Functions**
Arrow functions are a modern way to write functions. They are shorter and easier to use.  

#### **Why Arrow Functions?**
1. Less typing: You can skip writing the `function` keyword.
2. Cleaner syntax: If your function has one line, you can skip the `{}` and `return`.
3. They do **not have their own `this` context**, which is helpful in certain cases (like when used inside `setTimeout`).

**Code Examples:**  
```javascript
// Traditional function
function add(a, b) {
  return a + b;
}

// Arrow function
const addArrow = (a, b) => a + b;

console.log(add(5, 10)); // 15
console.log(addArrow(5, 10)); // 15

// Arrow function with one parameter
const greet = name => `Hello, ${name}`;
console.log(greet("Alice")); // Hello, Alice
```

---

### **3. Template Literals**
Template literals make string handling easier by letting us embed variables and expressions directly in strings using `${}`.  

#### **Why Template Literals?**
1. Avoid messy concatenation (`+`).
2. Write multi-line strings without `\n`.

**Code Examples:**  
```javascript
const name = "John";
const age = 25;

// Traditional string concatenation
const oldStyle = "Hi, I am " + name + " and I am " + age + " years old.";
console.log(oldStyle);

// Using template literals
const newStyle = `Hi, I am ${name} and I am ${age} years old.`;
console.log(newStyle);

// Multiline string
const multiLine = `This is line 1
This is line 2
This is line 3`;
console.log(multiLine);
```

---

### **4. Destructuring**
Destructuring is a way to extract values from arrays or objects and store them in variables.

#### **Why Use Destructuring?**
1. Simplifies code: Extract only what you need.
2. Works well with nested data.

**Code Examples:**  

**Array Destructuring:**
```javascript
const colors = ["red", "green", "blue"];

// Traditional way
const firstColor = colors[0];
const secondColor = colors[1];

// Using destructuring
const [first, second] = colors;

console.log(first); // "red"
console.log(second); // "green"
```

**Object Destructuring:**
```javascript
const person = { name: "Alice", age: 30, job: "Engineer" };

// Traditional way
const name = person.name;
const age = person.age;

// Using destructuring
const { name: personName, age: personAge } = person;

console.log(personName); // "Alice"
console.log(personAge); // 30
```

---

### **5. Promises and `async/await`**
#### **Promises**
Promises are used to handle asynchronous tasks like fetching data from an API.

1. A **Promise** represents something that will **resolve** or **reject** in the future.
2. `.then()` is used when the promise is successful.
3. `.catch()` handles errors.

**Example:**  
```javascript
const fetchData = new Promise((resolve, reject) => {
  const success = true; // Simulate success or failure
  setTimeout(() => {
    if (success) resolve("Data loaded");
    else reject("Error loading data");
  }, 1000);
});

fetchData
  .then((data) => console.log(data)) // "Data loaded"
  .catch((error) => console.error(error));
```

#### **Async/Await**
Async/await is a simpler way to work with Promises.

1. Use `async` before a function to make it asynchronous.
2. Use `await` to pause the function until a Promise resolves.

**Example:**  
```javascript
const fetchDataAsync = async () => {
  try {
    const data = await fetchData; // Waits for the promise to resolve
    console.log(data); // "Data loaded"
  } catch (error) {
    console.error(error); // Handles errors
  }
};

fetchDataAsync();
```

---

### **6. Array Methods (`map`, `filter`, `reduce`)**
These methods are used for working with arrays in a functional way.

#### **`map`**  
Transforms every element of an array.

**Example:**
```javascript
const numbers = [1, 2, 3];
const squares = numbers.map((num) => num * num);
console.log(squares); // [1, 4, 9]
```

#### **`filter`**  
Filters elements based on a condition.

**Example:**
```javascript
const numbers = [1, 2, 3, 4, 5];
const evenNumbers = numbers.filter((num) => num % 2 === 0);
console.log(evenNumbers); // [2, 4]
```

#### **`reduce`**  
Reduces an array to a single value.

**Example:**
```javascript
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum); // 10
```

---

### **Mini Project: To-Do List**
Now, let's use everything we've learned in a project to manage tasks.

**What the To-Do List Does:**
1. Add tasks.
2. Display tasks.
3. Filter completed tasks.
4. Save tasks with a delay using Promises and `async/await`.

**Code Example:**
```javascript
// Task List
let tasks = [];

// Add Task
const addTask = (id, description) => {
  tasks.push({ id, description, completed: false });
};

// Mark Task as Complete
const completeTask = (id) => {
  tasks = tasks.map((task) => 
    task.id === id ? { ...task, completed: true } : task
  );
};

// Show All Tasks
const showTasks = () => {
  tasks.forEach(({ id, description, completed }) => {
    console.log(`${id}: ${description} - ${completed ? "Done" : "Pending"}`);
  });
};

// Save Tasks (Simulate delay)
const saveTasks = () => {
  return new Promise((resolve) => {
    setTimeout(() => resolve("Tasks saved!"), 1000);
  });
};

// Use async/await to handle saving tasks
const main = async () => {
  addTask(1, "Buy groceries");
  addTask(2, "Clean the house");
  completeTask(1);

  console.log("Tasks:");
  showTasks();

  console.log("Saving tasks...");
  const message = await saveTasks();
  console.log(message);
};

main();
```

This combines all the ES6+ features into one practical example!