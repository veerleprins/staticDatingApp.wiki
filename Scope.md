## Scope
**Scoping** in JavaScript means determining the location of variables, objects (arrays), and functions in your code so that they are accessible as you run the code. So the location determines the scope of these variables, objects (arrays), and functions. We can divide the scope into *global scope* and *local scope* [(Tolulope, 2018)](https://medium.com/backticks-tildes/understanding-hoisting-and-scoping-in-javascript-39ea7b41e31).

### Global scope
**Global scopes** are the variables that can be used globally (= everywhere in the code) [(Engel, 2019)](https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558). There is only one Global scope in a JavaScript document: The area outside all functions and blocks. 

#### Example global scope
An example of a global scope is given in the code below. The variable '*message*' can be printed within the 'logText' function without it having to be included in it's parameters. The variable 'message' is therefore in the global scope:

```javascript
let message = "Welcome everyone";
console.log("First messsage: ", message);

function logText() {
  console.log("Second message: ", message);
}
logText();
```
**OUTPUT**:

```
> First message: Welcome everyone
> Second message: Welcome evereyone
```

### Local scope
**Local scopes** are the variables that can only be used locally. Within local scope there are the *block scope* and *function scope*. 

The *function scope* is the declaration of a variable in a function. The *block scope* is the declaration of a variable in a 'block' such as an if / else statement, while loop or for loop. There is a difference in the function scope and block scope with the variables var, let and const. A variable called with 'var' is always in a function scope. The variables 'let' and 'const' are always in block scopes [(Tsai, 2018)](https://dev.to/sandy8111112004/javascript-introduction-to-scope-function-scope-block-scope-d11).

But the idea behind it is the same for both: The variable declared in a function or block can only be used within this function or block (and in the nested functions or blocks).


#### Example local scope
When we assign a text to the variable '*messageTwo*' inside the 'logText' function, it will not be recognized outside the local scope. When logging the 'messageTwo' outside the 'logText' function, the message 'Bye bye everyone' from the logText function is not recognized. As output we will see an 'ReferenceError'. An example is shown below:

```javascript
let message = "Welcome everyone";
console.log('First message: ', message);

function logText() {
  let messageTwo = "Bye bye everyone";
}
logText();

console.log('Second message: ', messageTwo)
```
**OUTPUT**
```
> First message: Welcome everyone
> ReferenceError: messageTwo is not defined...
```

But when we log '*messageTwo*' in the 'logText' function, it is recognized within the local scope. For this reason, the message "Welcome everyone" is displayed first, then the new message: "Bye bye everyone" because the variable 'messageTwo' is created and displayed in the local scope. But when we want to display the variable 'messageTwo' in the global scope, this is not possible. For this reason, the last thing we see is a 'ReferenceError'. An example is shown below:

```javascript
let message = "Welcome everyone";
console.log('First message: ', message);

function logText() {
  let messageTwo = "Bye bye everyone";
  console.log('Second message ', messageTwo);
}
logText();

console.log('Third message: ', messageTwo);
```
**OUTPUT**
```
> First message: Welcome everyone
> Second message: Bye bye everyone
> ReferenceError: messageTwo is not defined...
```