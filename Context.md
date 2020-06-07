When you talk about **context** in JavaScript, it is more often about the keyword ```this```. The context in code is simply how you use it in the spoken language. For example, you don't say, "My laptop is crashing. My crashing laptop is extremely annoying." What you do say is, "My laptop is crashing, ```this``` is extremely annoying". So the value of ```this``` refers to the context in which it is located. In code, this basically works the same. The **context** in JavaScript refers to the value of the keyword ```this```: *a reference to the object executing the code* [(Patro, 2018)](https://codeburst.io/all-about-this-and-new-keywords-in-javascript-38039f71780c), [(Engel, 2019)](https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558), [(Witkowski, 2017)](https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e).

# Types of context in code
There are three types of context in the code where you can invoke the keyword  ```this```:

1. Global space
2. Object
3. Classes

## 1. Global space
When we call the keyword ```this``` in the **global space**, it refers to the execution scope (For more information about scoping: [scoping](https://github.com/veerleprins/staticDatingApp/wiki/Scope)). This is the first object and therefore the standard object in which we write and read our code.

### Example global space
As an example, I called the word ```this``` in the browser console. The moment we do this, we see a very long list of code. This long list of code is called the *window object*. So it is an object that shows all the information about that specific window of your browser. This information are for example functions and variables. 

```javascript
console.log(this);
```

The output in the browser will be something like this:


<img alt="Screenshot window object" src="https://user-images.githubusercontent.com/35265583/83445867-0fefce80-a44e-11ea-81bf-3936c70a55c4.png">


When we call ```this``` within Node.js in the terminal, we see an empty object. This is because, as I said, the window object contains information about that particular browser tab. But within the terminal there is no browser so it contains the outermost object with no information encoded yet [(Gisder-Dubé, 2018)](https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/). This object within Node.js is called *global* [(2018)](https://medium.com/better-programming/understanding-the-this-keyword-in-javascript-cb76d4c7c5e8#:~:text=%E2%80%9Cthis%E2%80%9D%20Refers%20to%20an%20Invoker,contains%20the%20method%20being%20invoked)

```javascript
console.log(this);
```

OUTPUT: 
```javascript
{}
```

## 2. Object context
The second context is when we invoke the keyword ```this``` in a **self-written object**. When we invoke ```this``` we see all the information about that specific object. These can be, for example, key values ​​or functions within that specific object. This is actually the same as with the global space, but then in a self-written object. Compared to the window object, it often contains fewer lines of code.

### Example object space
As an example I created an object with two functions. The first function *firstFunction* returns a string with 'this is a keyword object'. The second function *thisObject* returns the keyword ```this```. So when we call the *thisObject* function within the object *obj*, we will see all the information about the *obj* object.

```javascript
var obj = {
  firstFunction : function() {
    return 'this is a keyword object';
  },
  thisObject : function() {
    return this;
  }
};

console.log(obj.thisObject());
```

In the console we then see the object that consists of two key values, the values ​​of which are the two functions that have been created: the *firstFunction* and the *thisObject* function:

OUTPUT: 
```javascript
{
  firstFunction: [Function: firstFunction],
  thisObject: [Function: thisObject]
}
```

This means that the context is the total object *obj* and because ```this``` is called in it, it shows all information about the *obj* object in the console.

## 3. Classes
The last context is where we invoke the keyword ```this``` in a **class**. When we call ```this``` within a class, we don't see all functions within this class. This is different compared to the context of an object. I made an example to explain ```this``` within a class.

### Example class
As an example I created the class *Person* with a constructor, get and set methods and a function. 
When we create a new person *newPerson*, the name and age is stored within the Person class and therefore in ```this```. When we call the function *whatIsThis* within this person class, we won't see all the information that is given to our class. We only see the stored key values ​​within the class *Person*.

```javascript
class Person {
  constructor (name, age) {
    this._name = name;
    this._age = age;
  }
  get name() {
    return this._name;
  }
  set name(newName) {
    this._name = newName;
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
Person { _name: 'John', _age: 33 }
```


The nice thing about a class is that it always contains different values. The moment a new person is created, the *this._name* and *this._age* contain different values:

```javascript
class Person {
  constructor (name, age) {
    this._name = name;
    this._age = age;
  }
  get name() {
    return this._name;
  }
  set name(newName) {
    this._name = newName;
  } 
  whatIsThis () {
    return this;
  }
}

let newPerson = new Person('John', 33);
let secondPerson = new Person('Anita', 35);
console.log(newPerson.whatIsThis());
console.log(secondPerson.whatIsThis());
```

OUTPUT:
```javascript
Person { _name: 'John', _age: 33 }
Person { _name: 'Anita', _age: 35 }
```
