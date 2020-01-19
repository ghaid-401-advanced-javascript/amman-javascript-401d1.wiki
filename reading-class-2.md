Functional programming: 
_________________________________________________
the difference between pure code and impure code is:
Pure code --> has no side effects, you'll get same results every time you run it.
Impure code --> has side effects, running it twice is different from running it once.

The distinction between pure code and impure code identifies functional programming. Functional programming is about modeling your solution as pure functions.
Pure function will always be a pure function if it always returns the same result if the same values are passed into it and it doesn’t modify values outside of its scope and thats what makes it independent.

Pure function :
________________________
function multiply(x,y) {
  return x * y
}
console.log(multiply(3,5));

Impure function : 
________________________
var tax = .075;
function calculateMealPrice( mealTotal ) {
  let mealTax = (mealTotal * tax);
  mealTotal += mealTax;
  console.log('Tax Charged:', mealTax);
  return mealTotal;
}
let total = calculateMealPrice( 150 )
console.log(total)
_________________________________________________


Higher order function
 A higher order function: is simply a function that operates on other functions. They can take in a function as input, or return one as output.
 
________________________

Squaring numbers in an array with the Higher-order function map:

const arr1 = [1, 2, 3];
const arr2 = arr1.map(function(item) {
  return item * item;
});
console.log(arr2); // [1,4,9] 

_________________________________________________

When methods or properties are attached to object’s prototype they become available for use on that object.When you use class and extends keywords internally JavaScript will still use prototype-based inheritance.
for example : 

Prototypal Inheritance
________________________

function Animal(name) {
  this.name = name;
}
Animal.prototype.walk = function() {}

function Bird(name) {
  // I can do all the things animals can do!
  Animal.call(this, name);
}
// Unlike other animals, birds can fly
Bird.prototype.fly = function() {}
_________________________________________________
The same thing with classes 
________________________

function() becomes class {}
call() becomes extends

class Animal {
  constructor(name) {
    this.name  = name;
  }

  walk() {}
}

// Thanks to 'extends', all birds can now do all things animals can
class Bird extends Animal {
  // Birds can also do their own thing.
  fly() {}
}