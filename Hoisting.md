Before our JavaScript can be used / viewed on a site, a compiler must first read our JavaScript file. The compiler does this by reading every line of our code. Now you would think that if a variable is called before it is declared, the output will give an error. The funny thing is that this is not the case. This is due to the concept of **hoisting**. To understand this concept well, I made an example to explain what exactly happens during hoisting.

## Example
First I created a function that shows a welcome text with the variable 'name'. After this I call the function and give the variable the value 'John'. We therefore expect that the output will say: 'Hello there John':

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
But what if we call the function and give a value before we have created the function at all? We would expect to get an error here. But as we can see, the welcome message is still displayed: 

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

It seems that all declarations (regardless of where they have been declared) are placed at the top of our global scope or local scope (For more information about local or global scope you can read my other wiki document: [scoping](https://github.com/veerleprins/staticDatingApp/wiki/Scope)). This is how hoisting is often explained to others. However, these declarations are not really moved to the top of our code: nothing changes in our code editor. What does happen is the following: *The moment the compiler reads our JavaScript file, the declarations are stored in the memory*. Since these declarations are stored during the compile phase, we can acces these declarations before they are created. Note that it is constantly about *declaring* within hoisting. 

https://codeburst.io/javascript-what-is-hoisting-dfa84512dd28


[(Sandhu, 2018)](https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1)
