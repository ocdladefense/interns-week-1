# interns-week-1



## Coding review and coding exercise
Come prepared to explain the concept of a "Promise" in programming in general.  

Specifically read about the implementation of Promises in JavaScript.  I suggest writing some code that exemplifies the use of Promises as described in https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise.  

During the interview, be prepared to explain how any given block of code works both conceptually and programmatically.  For example, the code setTimeout(() => console.log("Hello World!"), 1500) has at least two explanations: 1) "Wait a second-and-a-half before logging the text, Hello World, to the console; and 2) Execute the setTimeout function with two arguments: an anonymous function that logs Hello World to the console and the integer, 1500.  


```javascript
console.log("1: Synchronous Start");

setTimeout(() => {
  console.log("2: Macrotask (Timeout)");
}, 0);

Promise.resolve().then(() => {
  console.log("3: Microtask (Promise)");
});

queueMicrotask(() => {
  console.log("4: Microtask (Explicit)");
});

console.log("5: Synchronous End");
```

## Order of execution:
Remember, all top-level code is executed synchronously: 
* console.log()
* setTimeout()
* Promise.resolve().then()
* queueMicrotask()
* console.log()

### Order of output:
1) Synchronous Start (Runs immediately on the main call stack).
5) Synchronous End (Runs immediately on the main call stack).
3) Microtask (Promise) (The stack is empty, so the Event Loop switches to the high-priority microtask queue).
4) Microtask (Explicit) (The Event Loop stays in the microtask queue until it is completely empty).
2) Macrotask (Timeout) (The microtask queue is empty, so the Event Loop moves to the lower-priority task queue).


## Other concepts we will be addressing
Additionally, be prepared to discuss these concepts:
* Abstraction
* Encapsulation
* Separation of concerns
* Block scope
* Functional programming
* Promises
* Function definitions
