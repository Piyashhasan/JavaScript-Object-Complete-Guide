<!-- Banner (replace with your image if available) -->
<p align="center">
  <img src="https://miro.medium.com/v2/0*1-GpzIUp7bgbDl6X.jpeg" />
</p>

<h1 align="center">🎯 JavaScript Object - Complete Guide</h1>

> ✅ _Author_: [Piyash Hasan](https://github.com/piyashhasan)  
> 📝 _Topic_: All About javaScript Object </br>
> 📅 _Published_: 05 February 2026

> A comprehensive documentation covering everything you need to know about JavaScript Objects, from basics to advanced concepts. 🚀

---

## Table of Contents

1. [Introduction to Objects](#1-introduction-to-objects)
2. [Object Creation Methods](#2-object-creation-methods)
3. [Object Property Manipulation](#3-object-property-manipulation)
4. [Object Destructuring](#4-object-destructuring)
5. [Default Property Values](#5-default-property-values)
6. [Property Aliasing in Destructuring](#6-property-aliasing-in-destructuring)
7. [Built-in Object Methods](#7-built-in-object-methods)
8. [Object Methods](#8-object-methods)
9. [Nested Objects](#9-nested-objects)
10. [Property Existence Verification](#10-property-existence-verification)
11. [Object Iteration](#11-object-iteration)
12. [JSON Operations](#12-json-operations)
13. [Constructor Functions](#13-constructor-functions)
14. [The `this` Keyword](#14-the-this-keyword)
15. [Getters and Setters](#15-getters-and-setters)
16. [Object Freezing and Sealing](#16-object-freezing-and-sealing)
17. [Object Property Descriptors](#17-object-property-descriptors)
18. [Prototypes and Inheritance](#18-prototypes-and-inheritance)

---

## 1. Introduction to Objects

Objects are one of JavaScript's fundamental data types. They are collections of key-value pairs where keys are strings (or Symbols) and values can be any data type.

**Key Characteristics:**

- Objects store data in key-value pairs
- Values can be primitive types, arrays, functions, or other objects
- Objects are mutable and passed by reference
- Objects are used to represent real-world entities

```javascript
// Simple object representation
const person = {
  name: "John Doe",
  age: 30,
  isEmployed: true,
};
```

---

## 2. Object Creation Methods

### 2.1 Object Literal Syntax

The most common and straightforward way to create objects.

```javascript
// Empty object
const emptyObject = {};

// Object with properties
const user = {
  firstName: "Alice",
  lastName: "Smith",
  age: 28,
  email: "alice@example.com",
};

// Object with nested properties
const employee = {
  name: "Bob",
  contact: {
    email: "bob@company.com",
    phone: "+1234567890",
  },
};
```

### 2.2 Using the `new` Keyword

Creating objects using the Object constructor.

```javascript
// Using Object constructor
const person = new Object();
person.name = "Charlie";
person.age = 35;

// Alternative (less common)
const car = new Object({
  brand: "Toyota",
  model: "Camry",
  year: 2023,
});
```

### 2.3 Object.create() Method

Creates a new object with a specified prototype.

```javascript
const personPrototype = {
  greet() {
    return `Hello, I'm ${this.name}`;
  },
};

const person = Object.create(personPrototype);
person.name = "David";
console.log(person.greet()); // "Hello, I'm David"
```

---

## 3. Object Property Manipulation

### 3.1 Accessing Object Properties

**Dot Notation:**

```javascript
const user = {
  name: "Emma",
  age: 25,
};

console.log(user.name); // "Emma"
console.log(user.age); // 25
```

**Bracket Notation:**

```javascript
const user = {
  name: "Emma",
  "favorite color": "blue",
};

console.log(user["name"]); // "Emma"
console.log(user["favorite color"]); // "blue"

// Dynamic property access
const propertyName = "age";
console.log(user[propertyName]); // 25
```

### 3.2 Adding/Inserting Properties

```javascript
const person = {
  name: "Frank",
};

// Add new property - dot notation
person.age = 30;

// Add new property - bracket notation
person["email"] = "frank@example.com";

// Add multiple properties
Object.assign(person, {
  country: "USA",
  occupation: "Developer",
});

console.log(person);
// { name: "Frank", age: 30, email: "frank@example.com", country: "USA", occupation: "Developer" }
```

### 3.3 Updating Properties

```javascript
const product = {
  name: "Laptop",
  price: 1000,
};

// Update existing property
product.price = 1200;
product["name"] = "Gaming Laptop";

console.log(product);
// { name: "Gaming Laptop", price: 1200 }
```

### 3.4 Deleting Properties

```javascript
const user = {
  name: "Grace",
  age: 28,
  temp: "temporary data",
};

// Delete property
delete user.temp;
delete user["age"];

console.log(user); // { name: "Grace" }

// Check if deletion was successful
console.log(delete user.name); // true
console.log(delete user.nonExist); // true (no error)
```

---

## 4. Object Destructuring

### 4.1 Basic Object Destructuring

Extract properties from objects into distinct variables.

```javascript
const user = {
  name: "Henry",
  age: 32,
  email: "henry@example.com",
  country: "Canada",
};

// Basic destructuring
const { name, age } = user;
console.log(name); // "Henry"
console.log(age); // 32

// Destructuring all properties
const { name: userName, age: userAge, email, country } = user;
```

### 4.2 Nested Object Destructuring

```javascript
const person = {
  name: "Isabel",
  address: {
    street: "123 Main St",
    city: "New York",
    zipCode: "10001",
  },
};

// Nested destructuring
const {
  name,
  address: { city, zipCode },
} = person;

console.log(city); // "New York"
console.log(zipCode); // "10001"
```

---

## 5. Default Property Values

Assign default values when destructuring to handle undefined properties.

```javascript
const user = {
  name: "Jack",
  age: 25,
};

// Default values in destructuring
const { name, age, country = "USA", occupation = "Developer" } = user;

console.log(name); // "Jack"
console.log(country); // "USA" (default)
console.log(occupation); // "Developer" (default)

// Function parameters with defaults
function createUser({ name, age = 18, role = "user" } = {}) {
  return { name, age, role };
}

console.log(createUser({ name: "Kate" }));
// { name: "Kate", age: 18, role: "user" }
```

---

## 6. Property Aliasing in Destructuring

Rename properties while destructuring.

```javascript
const user = {
  name: "Liam",
  age: 29,
  email: "liam@example.com",
};

// Alias properties
const { name: fullName, age: userAge, email: emailAddress } = user;

console.log(fullName); // "Liam"
console.log(userAge); // 29
console.log(emailAddress); // "liam@example.com"

// Alias with default values
const { country: userCountry = "Unknown" } = user;

console.log(userCountry); // "Unknown"
```

---

## 7. Built-in Object Methods

### 7.1 Object.keys()

Returns an array of object's property names.

```javascript
const person = {
  firstName: "Maria",
  lastName: "Garcia",
  age: 31,
};

const keys = Object.keys(person);
console.log(keys); // ["firstName", "lastName", "age"]
```

### 7.2 Object.values()

Returns an array of object's property values.

```javascript
const person = {
  firstName: "Maria",
  lastName: "Garcia",
  age: 31,
};

const values = Object.values(person);
console.log(values); // ["Maria", "Garcia", 31]
```

### 7.3 Object.entries()

Returns an array of [key, value] pairs.

```javascript
const person = {
  firstName: "Maria",
  lastName: "Garcia",
  age: 31,
};

const entries = Object.entries(person);
console.log(entries);
// [["firstName", "Maria"], ["lastName", "Garcia"], ["age", 31]]

// Converting back to object
const newObj = Object.fromEntries(entries);
console.log(newObj); // { firstName: "Maria", lastName: "Garcia", age: 31 }
```

### 7.4 Object.assign()

Copies properties from source objects to a target object.

```javascript
// Syntax: Object.assign(target, ...sources)

const target = { a: 1, b: 2 };
const source1 = { b: 3, c: 4 };
const source2 = { c: 5, d: 6 };

const result = Object.assign(target, source1, source2);
console.log(result); // { a: 1, b: 3, c: 5, d: 6 }
console.log(target); // { a: 1, b: 3, c: 5, d: 6 } (target is modified)

// Clone an object (shallow copy)
const original = { x: 1, y: 2 };
const clone = Object.assign({}, original);

// Merge multiple objects
const merged = Object.assign(
  {},
  { name: "Nick" },
  { age: 27 },
  { city: "Boston" },
);
console.log(merged); // { name: "Nick", age: 27, city: "Boston" }
```

### 7.5 Object.create()

Creates a new object with specified prototype.

```javascript
const personProto = {
  greet() {
    return `Hello, my name is ${this.name}`;
  },
};

const person = Object.create(personProto);
person.name = "Olivia";

console.log(person.greet()); // "Hello, my name is Olivia"

// Create object with null prototype
const noProto = Object.create(null);
noProto.name = "Test";
console.log(noProto.toString); // undefined (no inherited methods)
```

---

## 8. Object Methods

Methods are functions stored as object properties.

### 8.1 Defining Methods

```javascript
// Method definition (ES6)
const calculator = {
  value: 0,

  add(num) {
    this.value += num;
    return this;
  },

  subtract(num) {
    this.value -= num;
    return this;
  },

  multiply(num) {
    this.value *= num;
    return this;
  },

  getResult() {
    return this.value;
  },
};

// Method chaining
calculator.add(10).multiply(2).subtract(5);
console.log(calculator.getResult()); // 15
```

### 8.2 Method Examples

```javascript
const user = {
  firstName: "Paul",
  lastName: "Anderson",
  age: 34,

  // Method to get full name
  getFullName() {
    return `${this.firstName} ${this.lastName}`;
  },

  // Method to check if adult
  isAdult() {
    return this.age >= 18;
  },

  // Method with parameters
  haveBirthday() {
    this.age++;
    return `Happy birthday! You are now ${this.age}`;
  },

  // Method returning object
  getInfo() {
    return {
      fullName: this.getFullName(),
      age: this.age,
      isAdult: this.isAdult(),
    };
  },
};

console.log(user.getFullName()); // "Paul Anderson"
console.log(user.isAdult()); // true
console.log(user.haveBirthday()); // "Happy birthday! You are now 35"
console.log(user.getInfo());
```

---

## 9. Nested Objects

Objects can contain other objects as property values.

### 9.1 Creating Nested Objects

```javascript
const company = {
  name: "Tech Corp",
  founded: 2010,

  address: {
    street: "456 Innovation Ave",
    city: "San Francisco",
    state: "CA",
    zipCode: "94102",

    coordinates: {
      latitude: 37.7749,
      longitude: -122.4194,
    },
  },

  employees: {
    count: 500,
    departments: {
      engineering: 200,
      sales: 150,
      marketing: 100,
      hr: 50,
    },
  },

  ceo: {
    name: "Quinn Roberts",
    age: 45,
    contact: {
      email: "quinn@techcorp.com",
      phone: "+1234567890",
    },
  },
};
```

### 9.2 Accessing Nested Properties

```javascript
// Accessing nested properties
console.log(company.address.city); // "San Francisco"
console.log(company.address.coordinates.latitude); // 37.7749
console.log(company.employees.departments.engineering); // 200

// Using bracket notation
console.log(company["ceo"]["contact"]["email"]); // "quinn@techcorp.com"

// Mixed notation
console.log(company.ceo["contact"].phone); // "+1234567890"
```

### 9.3 Modifying Nested Properties

```javascript
// Update nested property
company.address.city = "Los Angeles";
company.employees.count = 550;

// Add new nested property
company.address.country = "USA";
company.ceo.yearsInCompany = 12;

// Delete nested property
delete company.address.coordinates.longitude;
```

### 9.4 Optional Chaining (?.)

Safely access deeply nested properties.

```javascript
const user = {
  name: "Rachel",
  address: {
    city: "Chicago",
  },
};

// Without optional chaining (throws error if undefined)
// console.log(user.contact.email); // Error!

// With optional chaining (returns undefined)
console.log(user.contact?.email); // undefined
console.log(user.address?.city); // "Chicago"
console.log(user.address?.zipCode); // undefined

// Nested optional chaining
const data = {};
console.log(data.user?.profile?.settings?.theme); // undefined
```

---

## 10. Property Existence Verification

### 10.1 Using the `in` Operator

```javascript
const person = {
  name: "Sam",
  age: 28,
  email: "sam@example.com",
};

// Check if property exists
console.log("name" in person); // true
console.log("age" in person); // true
console.log("address" in person); // false

// Check inherited properties
console.log("toString" in person); // true (inherited from Object.prototype)
```

### 10.2 Using hasOwnProperty()

Check for own properties (not inherited).

```javascript
const person = {
  name: "Tina",
  age: 26,
};

console.log(person.hasOwnProperty("name")); // true
console.log(person.hasOwnProperty("age")); // true
console.log(person.hasOwnProperty("toString")); // false (inherited)

// Modern alternative
console.log(Object.hasOwn(person, "name")); // true
```

### 10.3 Using Undefined Check

```javascript
const user = {
  name: "Uma",
  age: 0,
  email: null,
};

// Checking with undefined
console.log(user.name !== undefined); // true
console.log(user.address !== undefined); // false

// Be careful with falsy values
console.log(user.age !== undefined); // true (0 is falsy but defined)
console.log(user.email !== undefined); // true (null is defined)
```

---

## 11. Object Iteration

### 11.1 for...in Loop

Iterates over enumerable properties.

```javascript
const person = {
  name: "Victor",
  age: 33,
  city: "Miami",
  occupation: "Designer",
};

// Iterate over properties
for (let key in person) {
  console.log(`${key}: ${person[key]}`);
}
// Output:
// name: Victor
// age: 33
// city: Miami
// occupation: Designer

// Filter own properties
for (let key in person) {
  if (person.hasOwnProperty(key)) {
    console.log(`${key}: ${person[key]}`);
  }
}
```

### 11.2 Object.keys() with forEach()

```javascript
const product = {
  name: "Smartphone",
  brand: "TechBrand",
  price: 699,
  inStock: true,
};

Object.keys(product).forEach((key) => {
  console.log(`${key}: ${product[key]}`);
});
```

### 11.3 Object.values() with forEach()

```javascript
const scores = {
  math: 95,
  science: 88,
  english: 92,
  history: 85,
};

Object.values(scores).forEach((score) => {
  console.log(`Score: ${score}`);
});

// Calculate average
const average =
  Object.values(scores).reduce((sum, score) => sum + score, 0) /
  Object.values(scores).length;
console.log(`Average: ${average}`);
```

### 11.4 Object.entries() with forEach()

```javascript
const inventory = {
  apples: 50,
  bananas: 30,
  oranges: 40,
};

Object.entries(inventory).forEach(([item, quantity]) => {
  console.log(`${item}: ${quantity} units`);
});

// Using for...of
for (const [key, value] of Object.entries(inventory)) {
  console.log(`${key}: ${value}`);
}
```

---

## 12. JSON Operations

### 12.1 JSON.stringify()

Converts JavaScript objects to JSON strings.

```javascript
const user = {
  name: "Wendy",
  age: 29,
  email: "wendy@example.com",
  hobbies: ["reading", "gaming", "cooking"],
};

// Basic conversion
const jsonString = JSON.stringify(user);
console.log(jsonString);
// {"name":"Wendy","age":29,"email":"wendy@example.com","hobbies":["reading","gaming","cooking"]}

// Pretty print with indentation
const prettyJson = JSON.stringify(user, null, 2);
console.log(prettyJson);
/*
{
  "name": "Wendy",
  "age": 29,
  "email": "wendy@example.com",
  "hobbies": [
    "reading",
    "gaming",
    "cooking"
  ]
}
*/

// Filter properties (replacer)
const filtered = JSON.stringify(user, ["name", "age"]);
console.log(filtered); // {"name":"Wendy","age":29}

// Custom replacer function
const customJson = JSON.stringify(
  user,
  (key, value) => {
    if (typeof value === "string") {
      return value.toUpperCase();
    }
    return value;
  },
  2,
);
```

### 12.2 JSON.parse()

Converts JSON strings to JavaScript objects.

```javascript
const jsonString = '{"name":"Xavier","age":31,"city":"Seattle"}';

// Parse JSON string
const user = JSON.parse(jsonString);
console.log(user.name); // "Xavier"
console.log(user.age); // 31

// Parse with reviver function
const jsonWithDate = '{"name":"Yara","createdAt":"2024-01-15T10:30:00.000Z"}';

const userData = JSON.parse(jsonWithDate, (key, value) => {
  if (key === "createdAt") {
    return new Date(value);
  }
  return value;
});

console.log(userData.createdAt instanceof Date); // true
```

### 12.3 Handling JSON Errors

```javascript
const invalidJson = '{"name": "Zoe", age: 25}'; // Missing quotes around 'age'

try {
  const parsed = JSON.parse(invalidJson);
  console.log(parsed);
} catch (error) {
  console.error("JSON parsing error:", error.message);
}

// Safely stringify with error handling
function safeStringify(obj) {
  try {
    return JSON.stringify(obj);
  } catch (error) {
    console.error("Stringify error:", error.message);
    return null;
  }
}
```

### 12.4 Working with Fetch API (Bonus)

```javascript
// Fetching JSON from API
async function fetchUserData() {
  try {
    const response = await fetch("https://api.example.com/user");
    const data = await response.json(); // Automatically parses JSON
    console.log(data);
  } catch (error) {
    console.error("Error fetching data:", error);
  }
}

// Sending JSON to API
async function createUser(userData) {
  try {
    const response = await fetch("https://api.example.com/users", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(userData),
    });
    const result = await response.json();
    return result;
  } catch (error) {
    console.error("Error creating user:", error);
  }
}
```

---

## 13. Constructor Functions

Constructor functions are templates for creating multiple similar objects.

### 13.1 Basic Constructor

```javascript
// Constructor function (convention: capitalize first letter)
function Person(name, age, occupation) {
  this.name = name;
  this.age = age;
  this.occupation = occupation;

  this.introduce = function () {
    return `Hi, I'm ${this.name}, ${this.age} years old, and I work as a ${this.occupation}.`;
  };
}

// Creating instances
const person1 = new Person("Adam", 30, "Engineer");
const person2 = new Person("Beth", 27, "Designer");

console.log(person1.introduce());
console.log(person2.introduce());
```

### 13.2 Adding Methods to Prototype

More efficient than adding methods in constructor.

```javascript
function Car(brand, model, year) {
  this.brand = brand;
  this.model = model;
  this.year = year;
}

// Add methods to prototype (shared across all instances)
Car.prototype.getInfo = function () {
  return `${this.year} ${this.brand} ${this.model}`;
};

Car.prototype.startEngine = function () {
  return `${this.brand} ${this.model} engine started!`;
};

const car1 = new Car("Honda", "Civic", 2022);
const car2 = new Car("Ford", "Mustang", 2023);

console.log(car1.getInfo()); // "2022 Honda Civic"
console.log(car2.startEngine()); // "Ford Mustang engine started!"
```

### 13.3 ES6 Class Syntax (Modern Alternative)

```javascript
class User {
  constructor(username, email) {
    this.username = username;
    this.email = email;
    this.createdAt = new Date();
  }

  getProfile() {
    return {
      username: this.username,
      email: this.email,
      memberSince: this.createdAt,
    };
  }

  updateEmail(newEmail) {
    this.email = newEmail;
    return `Email updated to ${newEmail}`;
  }
}

const user1 = new User("charlie_dev", "charlie@example.com");
console.log(user1.getProfile());
console.log(user1.updateEmail("charlie.new@example.com"));
```

---

## 14. The `this` Keyword

The `this` keyword refers to the object that is executing the current function.

### 14.1 `this` in Object Methods

```javascript
const person = {
  name: "Diana",
  age: 28,

  greet() {
    console.log(`Hello, I'm ${this.name}`);
  },

  getAge() {
    return this.age;
  },
};

person.greet(); // "Hello, I'm Diana"
console.log(person.getAge()); // 28
```

### 14.2 `this` in Regular Functions

```javascript
function showThis() {
  console.log(this);
}

showThis(); // Window object (in browser) or global (in Node.js)

// In strict mode
("use strict");
function showThisStrict() {
  console.log(this);
}

showThisStrict(); // undefined
```

### 14.3 call() Method

Invokes function with specific `this` value.

```javascript
const person1 = {
  name: "Edward",
  greet() {
    return `Hello, I'm ${this.name}`;
  },
};

const person2 = {
  name: "Fiona",
};

// Call person1's method with person2 as 'this'
console.log(person1.greet.call(person2)); // "Hello, I'm Fiona"

// With arguments
function introduce(age, city) {
  return `I'm ${this.name}, ${age} years old, from ${city}`;
}

const user = { name: "George" };
console.log(introduce.call(user, 35, "Portland"));
// "I'm George, 35 years old, from Portland"
```

### 14.4 apply() Method

Similar to call(), but takes arguments as an array.

```javascript
function introduce(age, city, occupation) {
  return `I'm ${this.name}, ${age} years old, from ${city}, working as ${occupation}`;
}

const user = { name: "Hannah" };

// Using apply with array of arguments
const args = [29, "Denver", "Teacher"];
console.log(introduce.apply(user, args));
// "I'm Hannah, 29 years old, from Denver, working as Teacher"

// Practical example: finding max in array
const numbers = [5, 6, 2, 3, 7];
const max = Math.max.apply(null, numbers);
console.log(max); // 7
```

### 14.5 bind() Method

Creates a new function with fixed `this` value.

```javascript
const person = {
  name: "Ian",
  greet() {
    return `Hello, I'm ${this.name}`;
  },
};

// Create bound function
const greetFunc = person.greet.bind(person);
console.log(greetFunc()); // "Hello, I'm Ian"

// Partial application
function multiply(a, b) {
  return a * b;
}

const double = multiply.bind(null, 2);
console.log(double(5)); // 10
console.log(double(8)); // 16

// Event handlers
const button = {
  label: "Click me",
  click() {
    console.log(`${this.label} was clicked`);
  },
};

// Without bind, 'this' would be the button element
// document.querySelector('button').addEventListener('click', button.click.bind(button));
```

### 14.6 Arrow Functions and `this`

Arrow functions don't have their own `this`; they inherit from parent scope.

```javascript
const person = {
  name: "Julia",
  hobbies: ["reading", "coding", "gaming"],

  // Regular function
  showHobbies() {
    this.hobbies.forEach(function (hobby) {
      // 'this' is undefined here (or window in non-strict mode)
      // console.log(`${this.name} likes ${hobby}`); // Error!
    });
  },

  // Arrow function solution
  showHobbiesArrow() {
    this.hobbies.forEach((hobby) => {
      // Arrow function inherits 'this' from parent
      console.log(`${this.name} likes ${hobby}`);
    });
  },
};

person.showHobbiesArrow();
// Julia likes reading
// Julia likes coding
// Julia likes gaming
```

---

## 15. Getters and Setters

Getters and setters allow controlled access to object properties.

### 15.1 Defining Getters

```javascript
const person = {
  firstName: "Kevin",
  lastName: "Miller",

  // Getter
  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  },
};

// Access like a property (no parentheses)
console.log(person.fullName); // "Kevin Miller"
```

### 15.2 Defining Setters

```javascript
const person = {
  firstName: "Laura",
  lastName: "Davis",

  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  },

  // Setter
  set fullName(name) {
    const parts = name.split(" ");
    this.firstName = parts[0];
    this.lastName = parts[1];
  },
};

// Use like property assignment
person.fullName = "Michael Brown";
console.log(person.firstName); // "Michael"
console.log(person.lastName); // "Brown"
console.log(person.fullName); // "Michael Brown"
```

### 15.3 Computed Properties with Getters

```javascript
const circle = {
  radius: 5,

  get diameter() {
    return this.radius * 2;
  },

  get circumference() {
    return 2 * Math.PI * this.radius;
  },

  get area() {
    return Math.PI * this.radius ** 2;
  },
};

console.log(circle.diameter); // 10
console.log(circle.circumference); // 31.41592653589793
console.log(circle.area); // 78.53981633974483
```

### 15.4 Data Validation with Setters

```javascript
const user = {
  _age: 0, // Convention: underscore for private property

  get age() {
    return this._age;
  },

  set age(value) {
    if (typeof value !== "number") {
      throw new TypeError("Age must be a number");
    }
    if (value < 0 || value > 150) {
      throw new RangeError("Age must be between 0 and 150");
    }
    this._age = value;
  },
};

user.age = 25;
console.log(user.age); // 25

// user.age = -5;  // RangeError: Age must be between 0 and 150
// user.age = "25"; // TypeError: Age must be a number
```

### 15.5 Using Object.defineProperty()

```javascript
const product = {
  _price: 100,
};

Object.defineProperty(product, "price", {
  get() {
    return `$${this._price}`;
  },

  set(value) {
    if (value < 0) {
      throw new Error("Price cannot be negative");
    }
    this._price = value;
  },
});

console.log(product.price); // "$100"
product.price = 150;
console.log(product.price); // "$150"
```

---

## 16. Object Freezing and Sealing

### 16.1 Object.freeze()

Prevents modifications to an object.

```javascript
const config = {
  apiUrl: "https://api.example.com",
  timeout: 5000,
};

Object.freeze(config);

// These operations will fail silently (or throw in strict mode)
config.apiUrl = "https://new-api.com"; // Ignored
config.newProp = "value"; // Ignored
delete config.timeout; // Ignored

console.log(config.apiUrl); // "https://api.example.com"
console.log(Object.isFrozen(config)); // true
```

### 16.2 Object.seal()

Prevents adding/removing properties but allows modification.

```javascript
const user = {
  name: "Nina",
  age: 27,
};

Object.seal(user);

user.name = "Nina Smith"; // Allowed (modification)
user.age = 28; // Allowed (modification)
user.email = "nina@example.com"; // Ignored (cannot add)
delete user.age; // Ignored (cannot delete)

console.log(user); // { name: "Nina Smith", age: 28 }
console.log(Object.isSealed(user)); // true
```

### 16.3 Object.preventExtensions()

Prevents adding new properties only.

```javascript
const product = {
  name: "Widget",
  price: 50,
};

Object.preventExtensions(product);

product.price = 75; // Allowed (modification)
product.category = "Tools"; // Ignored (cannot add)
delete product.price; // Allowed (deletion)

console.log(product); // { name: "Widget" }
console.log(Object.isExtensible(product)); // false
```

---

## 17. Object Property Descriptors

Property descriptors define how properties behave.

### 17.1 Getting Property Descriptors

```javascript
const person = {
  name: "Oscar",
};

const descriptor = Object.getOwnPropertyDescriptor(person, "name");
console.log(descriptor);
/*
{
  value: "Oscar",
  writable: true,
  enumerable: true,
  configurable: true
}
*/
```

### 17.2 Defining Properties with Descriptors

```javascript
const user = {};

Object.defineProperty(user, "name", {
  value: "Patricia",
  writable: false, // Cannot be changed
  enumerable: true, // Shows in for...in loops
  configurable: false, // Cannot be deleted or reconfigured
});

console.log(user.name); // "Patricia"
user.name = "Pat"; // Ignored (writable: false)
console.log(user.name); // "Patricia"

// Define multiple properties
Object.defineProperties(user, {
  age: {
    value: 32,
    writable: true,
    enumerable: true,
  },
  id: {
    value: "USER_001",
    writable: false,
    enumerable: false, // Won't show in for...in
  },
});
```

### 17.3 Property Descriptor Attributes

```javascript
const obj = {};

// writable: controls if value can be changed
Object.defineProperty(obj, "constant", {
  value: 42,
  writable: false,
});

// enumerable: controls if property appears in enumeration
Object.defineProperty(obj, "hidden", {
  value: "secret",
  enumerable: false,
});

// configurable: controls if property can be deleted or reconfigured
Object.defineProperty(obj, "permanent", {
  value: "forever",
  configurable: false,
});

console.log(Object.keys(obj)); // ["constant"] (hidden is not enumerable)
// delete obj.permanent;              // Error in strict mode
```

---

## 18. Prototypes and Inheritance

### 18.1 Prototype Chain

Every object in JavaScript has a prototype.

```javascript
const animal = {
  eats: true,
  walk() {
    return "Animal walks";
  },
};

const dog = Object.create(animal);
dog.barks = true;

console.log(dog.eats); // true (inherited from animal)
console.log(dog.barks); // true (own property)
console.log(dog.walk()); // "Animal walks" (inherited method)

// Check prototype
console.log(Object.getPrototypeOf(dog) === animal); // true
```

### 18.2 Constructor Prototype

```javascript
function Animal(name) {
  this.name = name;
}

Animal.prototype.eat = function () {
  return `${this.name} is eating`;
};

function Dog(name, breed) {
  Animal.call(this, name); // Call parent constructor
  this.breed = breed;
}

// Set up inheritance
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function () {
  return `${this.name} says Woof!`;
};

const myDog = new Dog("Rex", "Labrador");
console.log(myDog.eat()); // "Rex is eating" (inherited)
console.log(myDog.bark()); // "Rex says Woof!" (own method)
```

### 18.3 ES6 Class Inheritance

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }

  eat() {
    return `${this.name} is eating`;
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // Call parent constructor
    this.breed = breed;
  }

  bark() {
    return `${this.name} says Woof!`;
  }

  // Method overriding
  eat() {
    return `${super.eat()} dog food`;
  }
}

const myDog = new Dog("Max", "Golden Retriever");
console.log(myDog.eat()); // "Max is eating dog food"
console.log(myDog.bark()); // "Max says Woof!"
```

### 18.4 Prototype Methods

```javascript
const obj = { name: "Test" };

// Check if object is prototype of another
console.log(Object.prototype.isPrototypeOf(obj)); // true

// Check if property exists in prototype chain
console.log("toString" in obj); // true
console.log(obj.hasOwnProperty("toString")); // false

// Get prototype
console.log(Object.getPrototypeOf(obj)); // Object.prototype

// Set prototype
const newProto = {
  customMethod() {
    return "Custom";
  },
};
Object.setPrototypeOf(obj, newProto);
console.log(obj.customMethod()); // "Custom"
```

---

## Best Practices

1. **Use Object Literals** for simple objects
2. **Use Classes** for complex objects with behavior
3. **Avoid modifying prototypes** of built-in objects
4. **Use const** for object declarations to prevent reassignment
5. **Use Object.freeze()** for configuration objects
6. **Prefer Object.keys/values/entries** over for...in loops
7. **Use destructuring** for cleaner code
8. **Validate data** in setters
9. **Use optional chaining** (?.) for safe property access
10. **Keep objects shallow** when possible for better performance

---

## Common Patterns

### Singleton Pattern

```javascript
const Database = (function () {
  let instance;

  function createInstance() {
    return {
      connect() {
        return "Connected to database";
      },
      disconnect() {
        return "Disconnected";
      },
    };
  }

  return {
    getInstance() {
      if (!instance) {
        instance = createInstance();
      }
      return instance;
    },
  };
})();

const db1 = Database.getInstance();
const db2 = Database.getInstance();
console.log(db1 === db2); // true (same instance)
```

### Factory Pattern

```javascript
function createUser(type, name) {
  const user = { name };

  if (type === "admin") {
    user.role = "admin";
    user.permissions = ["read", "write", "delete"];
  } else {
    user.role = "user";
    user.permissions = ["read"];
  }

  return user;
}

const admin = createUser("admin", "Alice");
const regularUser = createUser("user", "Bob");
```

### Module Pattern

```javascript
const Calculator = (function () {
  // Private variables
  let result = 0;

  // Private methods
  function log(operation, value) {
    console.log(`${operation}: ${value}`);
  }

  // Public API
  return {
    add(num) {
      result += num;
      log("Added", num);
      return this;
    },

    subtract(num) {
      result -= num;
      log("Subtracted", num);
      return this;
    },

    getResult() {
      return result;
    },

    reset() {
      result = 0;
      return this;
    },
  };
})();

Calculator.add(10).subtract(3);
console.log(Calculator.getResult()); // 7
```

---

## Performance Tips

1. **Reuse objects** instead of creating new ones repeatedly
2. **Use Object.assign()** for shallow cloning
3. **Use spread operator** for merging objects: `{...obj1, ...obj2}`
4. **Avoid deep nesting** - keep objects flat when possible
5. **Use Maps** for frequent additions/deletions of key-value pairs
6. **Cache object property access** in loops
7. **Use WeakMap** for object metadata to prevent memory leaks

---

## Additional Resources

- [MDN Web Docs - Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
- [JavaScript.info - Objects](https://javascript.info/object)
- [Eloquent JavaScript - Objects and Arrays](https://eloquentjavascript.net/04_data.html)

---

## 🤝 Contributing

Contributions are welcome! If you find any errors or want to add more examples:

1. Fork the repository
2. Create your feature branch (git checkout -b feature/AmazingFeature)
3. Commit your changes (git commit -m 'Add some AmazingFeature')
4. Push to the branch (git push origin feature/AmazingFeature)
5. Open a Pull Request

---

## 🌟 Show Your Support

If you found this guide helpful, please give it a ⭐️!

---

## 📞 Connect

- _GitHub:_ [Piyash Hasan](https://github.com/Piyashhasan)
- _LinkedIn:_ [Piyash Hasan](https://www.linkedin.com/in/piyashhasan/)

---

<div align="center">
  <strong>Happy Coding! 🚀</strong>
  <br>
  Made with ❤️ by JavaScript Developers
</div>
