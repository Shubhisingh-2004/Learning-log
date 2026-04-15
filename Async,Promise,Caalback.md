## JavaScript Asynchronous Concepts

Today I learned about how JavaScript handles asynchronous operations using:

✅ 1. Callbacks
A callback is a function passed as an argument to another function.
Used to run code after another task finishes.
Example: setTimeout()

function greet(name, callback) {
   console.log("Hello " + name);
   callback();
}

greet("Shubhi", function() {
   console.log("Callback executed");
});
_____________________________________________________________________________________________
Callback Hell

Callback Hell happens when multiple asynchronous tasks are nested inside each other using callbacks, making the code difficult to read, manage, and debug.

❌ Example of Callback Hell

setTimeout(() => {
   console.log("Step 1 Completed");

   setTimeout(() => {
      console.log("Step 2 Completed");

      setTimeout(() => {
         console.log("Step 3 Completed");
      }, 1000);

   }, 1000);

}, 1000);
😵 Why It Is a Problem?
Code becomes messy and deeply nested
Hard to understand flow
Difficult to debug errors
Not scalable for large projects
✅ Solution I Learned

Use Promises or Async/Await instead of nested callbacks.
function step(msg) {
   return new Promise(resolve => {
      setTimeout(() => {
         console.log(msg);
         resolve();
      }, 1000);
   });
}

step("Step 1")
   .then(() => step("Step 2"))
   .then(() => step("Step 3"));

___________________________________________________________________________________________

✅ 2. Promises
Promises are used to handle asynchronous tasks better than callbacks.
A Promise has 3 states:
Pending
Resolved
Rejected

let promise = new Promise((resolve, reject) => {
   resolve("Task Completed");
});

promise.then((msg) => console.log(msg));
_____________________________________________________________________________________________
✅ 3. Async & Await
async makes a function return a promise.
await waits for a promise to finish.

async function fetchData() {
   let result = await Promise.resolve("Data Received");
   console.log(result);
}

fetchData();