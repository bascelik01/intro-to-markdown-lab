# Writing a class
1. What is a Class?
2. How Classes Work
3. Why Use Classes?
4. Getters and Setters
5. Inheritance
6. Static Methods



## 1. What is a Class?
[Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)

A class in JavaScript is a blueprint for creating objects with properties (data) and methods (functions).
It’s essentially syntactic sugar over the older constructor function + prototype pattern.

// Define a class
class Person {
  // The constructor runs when a new object is created
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  // Method
  greet() {
    console.log(`Hi, my name is ${this.name} and I’m ${this.age} years old.`);
  }
}
![capybara](https://i.pinimg.com/736x/28/bc/c3/28bcc3118a6b69f7646eeed9c5f769ea.jpg)

>this capy wants head tappy
>>be gentle
>>>it might be koala

// Create an object (instance of Person)
const person1 = new Person("Alice", 25);
person1.greet();  // Hi, my name is Alice and I’m 25 years old.


## 2. How Classes Work

When you create a class, you usually define:

A constructor → runs when a new object is created, setting up initial values.

Methods → functions that belong to the class and can be used by all objects created from it.

Properties → variables stored inside the class instance.

For example, if you want to represent people in your app, you might create a Person class with properties like name and age, and methods like greet().

## 3. Why Use Classes?

Without classes, you would need to create objects manually or use functions with prototypes. Classes provide:

Cleaner syntax → easier to read and understand.

Reusability → create multiple objects with the same structure.

Inheritance → build new classes from existing ones.

Encapsulation → keep data and behavior together.


## 4. Getters and Setters

**Classes can also use getters and setters to control how data is accessed or updated. This is useful when you don’t want other parts of your code to directly modify a property but instead go through a controlled method.**

*For example, a Rectangle class could use a getter for area so it’s automatically calculated whenever you access it, rather than storing it separately.*

``` class Rectangle {
  constructor(width, height) {
    this.width = width;
    this.height = height;
  }

  // Getter
  get area() {
    return this.width * this.height;
  }

  // Setter
  set widthValue(newWidth) {
    this.width = newWidth;
  }
}
```

const rect = new Rectangle(10, 5);
console.log(rect.area);   // 50 (uses getter)
rect.widthValue = 20;     // uses setter
console.log(rect.area);   // 100


## 5. Inheritance

**One of the most powerful features of classes is inheritance.
This allows one class to build on top of another. For example, you could have an Animal class and then extend it into more specific classes like Dog or Cat. The child classes inherit the parent’s properties and methods but can also add their own or override behavior.**

*This avoids code duplication and makes your structure more logical.*

``` class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    console.log(`${this.name} makes a noise.`);
  }
}

class Dog extends Animal {
  speak() {
    console.log(`${this.name} barks!`);
  }
}

const dog = new Dog("Buddy");
dog.speak(); // Buddy barks!
```


 ## 6. Static Methods

**Sometimes you need utility functions that don’t depend on an object’s data. For this, JavaScript classes support static methods. These belong to the class itself, not to its instances.**

*For example, a MathHelper class might have a static square() method you can call without creating an object first.*

``` class MathHelper {
  static square(n) {
    return n * n;
  }
}

console.log(MathHelper.square(5)); // 25
```
