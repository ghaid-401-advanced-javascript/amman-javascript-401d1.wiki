Javascript Runtime
V8 is the name of the runtime used in the Chrome web browser and in Node.js. 

Hoisting
In Javascript, variable and function declarations get “hoisted” to top of your code before it runs, when javascript runtime runs your code first it reorganizes what you have written.
code after hoisting:

var chars, result;
function upperCharList(list){
  var result, i, upper;
  result = [];
  for(i=0; i<list.length; i++){
    upper = list[i].toUpperCase();
    result.push(upper);
  }
  return result;
}

chars = ['a', 'b', 'c'];
result = upperCharList(chars);
console.log(result)

In Javascript, every synchronous function that is called is pushed onto a stack in V8. The function on top of the stack is always the function that is currently executing. 
When the function that is running returns it is “popped” off a stack. This stack is referred to as a Call Stack.

Node.js made the decision to have all asynchronous events be handled using error first callbacks(a callback is simply a function that is passed as an argument to another function). The main advantage of this is that all asynchronous methods have a consistent interface

error first” callbacks have the function signature (err, result) => {}

promises take time to make the code run and comes back to it later when its done 
console.log('Start');
goAndGetSomeData(params)
  .then( someData => {
    // that goAndGetSomeData function is done, and it seems to have returned `someData` ...
    // do some amazing work with someData and then return `something`
    return something;
  })
  .catch( error => {
    // if there was a problem, catch it and something with the error
  });
console.log('After');