The **context** in JavaScript is the value of the keyword ```this``` : *a reference to the object executing the code* [(Patro, 2018)](https://codeburst.io/all-about-this-and-new-keywords-in-javascript-38039f71780c). The keyword 'this' is used in code (for example JavaScript) just as you would in the spoken language. For example, you don't say, "My laptop is crashing. My crashing laptop is extremely annoying." What you do say is, "My laptop is crashing, ```this``` is extremely annoying". So the value of the word 'this' depends on where it is used. The same goes for the keyword 'this' in the code: It depends where (**the context**) it is being invoked [(Engel, 2019)](https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558), [(Witkowski, 2017)](https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e).

## Location of this
There are three contexts in the code where you can invoke the keyword ```this```:

1. Global space
2. Object
3. Classes

### 1. Global space
When we invoke the keyword ```this``` in the *global space* (
also called the *execution context* that refers to [scoping](https://github.com/veerleprins/staticDatingApp/wiki/Scope)), all information of the window object is displayed. This is because the window object is the beginning object where code is written and by default the execution context for reading and writing the code. The information of the displayed window object is very long and tells you everything about that specific window of your browser. We can see this by typing into the global space:

```javascript
console.log(this);
```
The output will be something like this:


<img alt="Screenshot window object" src="https://user-images.githubusercontent.com/35265583/83445867-0fefce80-a44e-11ea-81bf-3936c70a55c4.png">

### 2. Object space
When we invoke the keyword ```this``` in a *new object*, we see all the information about that specific object. This is very similar to the global space, but specifically for the new object.

#### Example object space
```javascript
var obj = {
  firstFunction : function() {
    return 'this is a keyword';
  },
  thisObject : function() {
    return this;
  }
};

console.log(obj.thisObject());
```

OUTPUT: 
```javascript
{
  firstFunction: [Function: firstFunction],
  thisObject: [Function: thisObject]
}
```

### 3. Classes
...

#### Example class
```javascript
class Person {
  constructor (name, age) {
    this.name = name;
    this.age = age;
  }
  whatIsThis () {
    return this;
  }
}

let newPerson = new Person('John', 33);
console.log(newPerson.whatIsThis());
```

OUTPUT:
```javascript
Person { name: 'John', age: 33 }
```