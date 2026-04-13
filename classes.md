# Day X - Classes & Objects in JavaScript

## 📌 What I Learned
- What are classes and objects in JavaScript
- How to create a class using `class` keyword
- Constructor function and use of `this`
- Object creation using `new`
- Inheritance using `extends`
- Using `super()` to call parent constructor
- Method overriding

## 💻 Code Example
```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log("Hello, my name is " + this.name);
  }
}

class Student extends Person {
  constructor(name, age, course) {
    super(name, age);
    this.course = course;
  }
}