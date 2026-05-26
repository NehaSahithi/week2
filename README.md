# Week 2 JavaScript Practice

This repository contains the JavaScript practice tasks completed during Week 2, covering advanced asynchronous patterns, data manipulation, and modular application design.

## Folder Structure & Demos

### 1. Data Manipulation & Copying
- **`datacopy.js`**: Demonstrates shallow copying using the spread operator (`...`).
- **`datacopy2.js`**: Demonstrates creating modified copies of objects without mutating the original.
- **`shallow-deep/`**: Contains exercises on handling nested objects, including:
  - `shallow.js`: Illustrates shared references in shallow copies.
  - `deepcopy.js`: Shows deep copying using `structuredClone()`.
  - `json.js`: Demonstrates object-to-JSON and JSON-to-object conversions.

### 2. Asynchronous JavaScript
- **`fetchapi.js`**: Implements data fetching from an API using both `.then()` chains and modern `async/await` syntax.
- **`promises/`**: Includes exercises on:
  - `synch.js` & `synchdemo.js`: Comparing synchronous vs. asynchronous execution order (including `setTimeout`).
  - `asynch-await.js`: Managing Promise fulfillment and rejection.

### 3. Application Logic & Patterns
- **`errorhandling.js`**: Demonstrates robust code execution using `try/catch` blocks.
- **`optionaldemo.js`**: Shows how to use optional chaining to safely access deep object properties.
- **`class-demo/`**: Contains object-oriented examples:
  - `classdemo.js`: Basics of class creation and instantiation.
  - `library.js`: A practical example of a class with methods.
- **`date handson/`**: Various scripts demonstrating date creation, formatting, conversion, and difference calculations.
- **`todo-app/`**: A modular application demonstrating task management (Add/Get/Complete) with separate validation logic.

### 4. Backend Demo
- **`backenedemo1/`**: An Express.js application featuring CRUD routes for user data management.

## How to Run the Demos

### Root-level & Module Demos
Run these directly using Node.js:
```bash
node <filename>.js
