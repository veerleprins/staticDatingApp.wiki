**Closures** in Javascript are functions that have access to the outer scope around this function, when this outer scope has already been returned (For more information about scopes, you can read my other wiki document about [scopes](https://github.com/veerleprins/staticDatingApp/wiki/Scope)). In other words: Closures ensure that we have access to the inner function when the outer function has already been executed. To illustrate closures in an imaginative way, I have created an example below [(Deb, 2019)](https://www.edureka.co/blog/closures-in-javascript/), [(Arora, 2018b)](https://blog.bitsrc.io/a-beginners-guide-to-closures-in-javascript-97d372284dda).

## Example
First I made the outer function called ```outerFunction```. Within this function I created a parameter ```firstDog``` and a new variable ```lastDog``` with the value of "Spike". I also created a nested function called ```innerfunction``` with the parameter ```secondDog``` that console logged the text "My dog ​​is called" with the variable ```firstDog```, ```secondDog``` and ```lastDog```. 
Then I saved the inner function as ```getInnerFunction``` and passed the text "Vicky" as parameter. The last thing I did was calling the inner function with the parameter "Badoo":

```javascript
function outerFunction (firstDog) {
  const lastDog = "Spike";
  return function innerFunction (secondDog) {
    console.log("My first dog is called "+ firstDog);
    console.log("My first dog is called "+ secondDog);
    console.log("My first dog is called "+ lastDog);
  }
}

let getInnerFunction = outerFunction("Vicky");
getInnerFunction("Badoo");
```

OUTPUT:
```
> My dog is called Vicky
> My dog is called Badoo
> My dog is called Spike
```

As output we will see the text 'My dog ​​is called Vicky', 'My dog is called Badoo' and 'My dog is called Spike' after the ```outerFunction``` function has been executed. So we see that the function ```innerFunction``` has access to the variable 'lastDog' in the outer ```outerFunction``` function. We also see that the ```firstDog``` is still console logged even if we no longer pass it as a parameter in the inner function. Because of this we know that the ```innerFunction`` was a *closure* [(Web Dev Simplified, 2019, 03:15–05:21)](https://www.youtube.com/watch?v=3a0I8ICR1Vg).
