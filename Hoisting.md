Before our JavaScript can be used / viewed on a site, a compiler must first scan our JavaScript file. Now you would think that if a variable or function is called before it is declared, the output will give an error. The funny thing is that this is not the case. This is due to the concept of **hoisting**. To understand this concept well, I made an example to explain what exactly happens during hoisting.

## Example
First I created a function that shows a welcome text with the variable 'name'. After this I call the function and give the variable the value 'John'. We therefore expect that the output will say: 'Hello there John'. In this case, our expectations are correct:

```javascript
function welcomeText (name) {
  console.log('Hello there ' + name);
}

welcomeText('John');
```

OUTPUT: 
```
> Hello there John
```

If we call the function and pass a value **before** we create the function, we expect an error to occur. But this is not the case. Instead, we still see the welcome message appear on the screen:

```javascript
welcomeText('John');

function welcomeText (name) {
  console.log('Hello there ' + name);
}
```

OUTPUT: 
```
> Hello there John
```

It seems that all declarations (regardless of where they have been declared) are placed at the top of our global scope or local scope (For more information about local or global scope you can read my other wiki document: [scoping](https://github.com/veerleprins/staticDatingApp/wiki/Scope)). This is how hoisting is often explained to others. However, these declarations are not really moved to the top of our code: nothing changes in our JavaScript file. What does happen is the following: *The moment the compiler scans our JavaScript file in the creation phase (microseconds before the code is executed), this compiler only scans the declarations and stores them in memory*. [(Morelli, 2017)](https://codeburst.io/javascript-what-is-hoisting-dfa84512dd28), [(Arora, 2018)](https://blog.bitsrc.io/hoisting-in-modern-javascript-let-const-and-var-b290405adfda)

## Lexical Environment
The 'memory' where these declarations are stored is called the **Lexical Environment**. This is basically a data structure that contains identifier-variable mapping, for example:

```
LexicalEnvironment = {
  welcomeText: < func >
}
```

Since these declarations are stored in this Lexical Environment, we can acces these declarations while executing the code before they are created in the source code.


## Note

Note that it is constantly about *declaring* functions and vars within hoisting [(Sandhu, 2018)](https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1). The moment we declare the variable and initialize it at the same time after we call this variable, an undefined will occur. I will show this in the example below:

```javascript
console.log(dog);
var dog = "Vicky";
```
OUTPUT: 
```
> undefined
```

This is because only the declarations are stored, but their values ​​are not. For "var" variables, this is stored as 'undefined' in the Lexical Environment by default.


Also, the moment we declare the variable with the ES6 let or const, we get an error:

```javascript
dog = "Vicky";
console.log(dog);
let dog;
```
OUTPUT: 
```
> ReferenceError: Cannot access 'dog' before initialization at Object.
```

The statements of let and const are also hoisted. It's just a bit more complicated, though: let and const statements don't get initialized. As a result, we see an error with these declarations.
