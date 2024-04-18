The call() and apply() methods are used to invoke a function in JavaScript, allowing you to specify the value of this and pass arguments to the function.

call() Method:
The call() method allows you to call a function with a specified this value and individual arguments.

Syntax:

javascript
Copy code
functionName.call(thisArg, arg1, arg2, ...);
functionName: The function to be called.
thisArg: The value to be passed as the this parameter inside the function when it is executed.
arg1, arg2, ...: Individual arguments to be passed to the function.
Example:

javascript
Copy code
function greet(message) {
  console.log(message + ', ' + this.name);
}

const person = { name: 'John' };
greet.call(person, 'Hello'); // Output: Hello, John
apply() Method:
The apply() method is similar to call(), but it accepts arguments as an array or an array-like object.

Syntax:

javascript
Copy code
functionName.apply(thisArg, [arg1, arg2, ...]);
functionName: The function to be called.
thisArg: The value to be passed as the this parameter inside the function when it is executed.
[arg1, arg2, ...]: An array or an array-like object containing arguments to be passed to the function.
Example:

javascript
Copy code
function greet(message) {
  console.log(message + ', ' + this.name);
}

const person = { name: 'John' };
greet.apply(person, ['Hello']); // Output: Hello, John
Differences:
call() accepts arguments individually, while apply() accepts arguments as an array.
In terms of performance, call() tends to be faster than apply() because it doesn't need to convert arguments into an array.
Both methods are useful for invoking functions with a specific this value and passing arguments, and the choice between them depends on how the arguments are structured and passed.