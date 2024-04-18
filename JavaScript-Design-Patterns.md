**Introduction:** When building JavaScript applications, we may encounter scenarios where we need to build objects in a certain predefined fashion or reuse a common class by modifying or adapting it to multiple use cases.

Programmers have faced set of recurring issues when developing applications. It's not convenient to solve these problems again and again. Over time some developers chose to document tried and tested ways to tackle these issues so others could refer back to the solutions with ease. 

As more and more developers chose to use these solutions and recognized their efficiency in solving their problems, they became accepted as a standard way of problem-solving and were given the name "design patterns"

**Definition:** Design patterns are repeatable template solutions for frequently occurring problems in JavaScript app development

### Elements of a Design Patter:
1. Pattern name - this is used to identify a pattern while communicating with other users, name given to the pattern

2. Problem - this describes the aim of the design pattern. It's a small description of the issue that the design pattern is trying to solve.

3. Solution - this is the solution to the problem at hand, made up of elements like classes, methods, interfaces etc. it's where the bulk of design pattern lies. 

4. Results - this is an analysis of how well the pattern was able to solve the problem. Things like space and time usage are discussed along with alternative approaches to solving the same problem

### Types of Design Patterns
1. **Creational patterns** are those that help solve problems around creating and managing new object instance in JavaScript. It can be as simple as limiting a class to having just one object.

Examples of creational design patterns are:
1. **Singleton** - Singleton pattern is one of the most commonly used design patterns. this comes handy when instantiating objects that are resource intensive

Singleton pattern can be applied in JavaScript is managing user authentication. In many web applications, you need to keep track of whether a user is logged in or not and access their authentication status from various parts of the application. Using the Singleton pattern ensures that there's only one instance of the authentication manager, maintaining a single source of truth for the user's authentication state. Here's how you can implement it:

javascript
 Copy code
// Authentication singleton

// Private methods

>      const AuthManager = (function () {
>       // Private variables
>       let loggedIn = false;
>       let user = null;

>     function login(username, password) {
>         // Authenticate the user here (dummy implementation)
>         if (username === "admin" && password === "password") {
>             loggedIn = true;
>             user = { username: username };
>             console.log("Login successful.");
>         } else {
>             console.log("Login failed. Invalid credentials.");
>         }
>     }

>     function logout() {
>         loggedIn = false;
>         user = null;
>         console.log("Logged out.");
>     }

>     function isLoggedIn() {
>         return loggedIn;
>     }

>     function getUser() {
>         return user;
>     }

>     // Public methods
>     return {
>         login: login,
>         logout: logout,
>         isLoggedIn: isLoggedIn,
>         getUser: getUser
>     };
   })();

>     // Example usage
>     AuthManager.login("admin", "password");
>     console.log(AuthManager.isLoggedIn()); // Output: true

>     const currentUser = AuthManager.getUser();
>     console.log(currentUser); // Output: { username: "admin" }

>     AuthManager.logout();
>      console.log(AuthManager.isLoggedIn()); // Output: false

     In this example:

> The AuthManager function is immediately invoked to create a closure, encapsulating private variables and functions.
> loggedIn and user are private variables that hold the authentication state and user information, respectively.
> Private methods like login(), logout(), isLoggedIn(), and getUser() handle user authentication and retrieval of authentication-related information.
> The getInstance() method returns the single instance of the AuthManager. Since we're only allowing one instance, we don't need to implement it explicitly, as in the previous example.
> When login() or logout() is called, it updates the authentication state, and isLoggedIn() reflects the current state. getUser() retrieves the user object if logged in.
> This ensures that there's only one instance of the authentication manager throughout the application, maintaining a single source of truth for user authentication state and information.

2. Factory - Provides solution in creating objects without using the conventional constructor. It takes in the configuration that you want and returns the newly created object. 

Let's consider a real-world example where the Factory Method pattern can be applied: a payment processing system.
In a payment processing system, you may have different payment methods such as credit card, PayPal, or bank transfer. Each payment method may have its own specific implementation details and logic for processing payments. The Factory Method pattern can be used to abstract the creation of payment method objects and provide a consistent interface for interacting with them.

Here's how you can implement it in JavaScript:
Copy code
// Payment interface
>     class Payment {
>            process(amount) {
>               throw new Error("Method 'process()' must be implemented");
>          }
>        }

>      // Concrete payment methods
>     class CreditCardPayment extends Payment {
>         process(amount) {
>             console.log(`Processing credit card payment for $${amount}`);
>             // Logic to process credit card payment
>          }
>      }

>      class PayPalPayment extends Payment {
>          process(amount) {
>              console.log(`Processing PayPal payment for $${amount}`);
>              // Logic to process PayPal payment
>          }
>      }

>      class BankTransferPayment extends Payment {
>          process(amount) {
>             console.log(`Processing bank transfer payment for $${amount}`);
>             // Logic to process bank transfer payment
>          }
>      }

>     // Payment Factory
>      class PaymentFactory {
>          createPayment(method) {
>              switch (method) {
>                  case "creditcard":
>                      return new CreditCardPayment();
>                  case "paypal":
>                      return new PayPalPayment();
>                 case "banktransfer":
>                      return new BankTransferPayment();
>                  default:
>                      throw new Error("Invalid payment method");
>              }
>          }
>      }

>      // Example usage
>      const paymentFactory = new PaymentFactory();

>      const creditCardPayment = paymentFactory.createPayment("creditcard");
>      creditCardPayment.process(100); // Output: Processing credit card payment for 00

>      const paypalPayment = paymentFactory.createPayment("paypal");
>      paypalPayment.process(50); // Output: Processing PayPal payment for 0

>       const bankTransferPayment = paymentFactory.createPayment("banktransfer");
>      bankTransferPayment.process(200); // Output: Processing bank transfer payment for 00


In this example:

The Payment class is an interface representing a generic payment method with a process() method that must be implemented by concrete subclasses.
CreditCardPayment, PayPalPayment, and BankTransferPayment are concrete payment methods that extend the Payment class and implement the process() method with their specific logic for processing payments.
The PaymentFactory class is responsible for creating instances of different payment methods based on a given method parameter.
The createPayment() method in the PaymentFactory uses a switch statement to determine the type of payment method to create and returns an instance of the corresponding class.
The example demonstrates creating different payment methods using the PaymentFactory, which creates the appropriate type of payment method object based on the provided method parameter.
This Factory Method pattern allows for the creation of different types of payment methods through a common interface (the factory method), providing flexibility and encapsulation for object creation in the payment processing system.

Another example of Factory method
In an e-commerce system, the Factory Method pattern can be applied to handle the creation of different types of products. Let's consider an example where the e-commerce platform sells various types of products, such as electronics, clothing, and books. Each product category may have its own specific implementation details and logic for creating product instances.

javascript
Copy code
> // Product interface
> class Product {
>     constructor(name, price) {
>         this.name = name;
>         this.price = price;
>     }

>     getDescription() {
>         throw new Error("Method 'getDescription()' must be implemented");
>     }
> }

> // Concrete product types
> class ElectronicsProduct extends Product {
>     getDescription() {
>         return `Electronic product: ${this.name}, $${this.price}`;
>     }
> }

> class ClothingProduct extends Product {
>     getDescription() {
>         return `Clothing product: ${this.name}, $${this.price}`;
>     }
> }

> class BookProduct extends Product {
>     getDescription() {
>         return `Book: ${this.name}, $${this.price}`;
>     }
> }

> // Product Factory
> class ProductFactory {
>     createProduct(category, name, price) {
>         switch (category) {
>             case "electronics":
>                 return new ElectronicsProduct(name, price);
>             case "clothing":
>                 return new ClothingProduct(name, price);
>             case "books":
>                 return new BookProduct(name, price);
>             default:
>                 throw new Error("Invalid product category");
>         }
>     }
> }

> // Example usage
> const productFactory = new ProductFactory();

> const laptop = productFactory.createProduct("electronics", "Laptop", 999);
> console.log(laptop.getDescription()); // Output: Electronic product: Laptop, 99

> const shirt = productFactory.createProduct("clothing", "T-shirt", 20);
> console.log(shirt.getDescription()); // Output: Clothing product: T-shirt, 0

> const novel = productFactory.createProduct("books", "Novel", 15);
> console.log(novel.getDescription()); // Output: Book: Novel, 5
In this example:

The Product class is an interface representing a generic product with a getDescription() method that must be implemented by concrete subclasses.
ElectronicsProduct, ClothingProduct, and BookProduct are concrete product types that extend the Product class and implement the getDescription() method with their specific descriptions.
The ProductFactory class is responsible for creating instances of different product types based on a given category parameter.
The createProduct() method in the ProductFactory uses a switch statement to determine the type of product to create and returns an instance of the corresponding class.
The example demonstrates creating different types of products using the ProductFactory, which creates the appropriate type of product object based on the provided category parameter.
This Factory Method pattern allows for the creation of different types of products through a common interface (the factory method), providing flexibility and encapsulation for object creation in the e-commerce system.


3. Prototype - The prototype design pattern is a quick and simple way of creating new objects from existing objects by cloning them. More useful for creating a copy of an existing object and  then modify it according to their needs. This approach saves time and effort by providing a starting point with predefined styles, formatting, and layout.

> // Employee prototype object
> const EmployeePrototype = {
>   fullName: "John Doe",
>   position: "Employee",
>   salary: 50000,
>   // Method to display employee information
>   displayInfo() {
>     console.log(`Name: ${this.fullName}`);
>     console.log(`Position: ${this.position}`);
>     console.log(`Salary: $${this.salary}`);
>   },
>   // Method to clone the prototype object
>   clone() {
>     const clonedEmployee = Object.create(this);
>     // Optionally, deep clone properties if needed
>     // clonedEmployee.fullName = this.fullName;
>     // clonedEmployee.position = this.position;
>     // clonedEmployee.salary = this.salary;
>     return clonedEmployee;
>   }
> };

> // Create a new employee based on the prototype
> const employee1 = EmployeePrototype.clone();
> employee1.fullName = "Alice Smith";
> employee1.position = "Manager";
> employee1.salary = 70000;

> // Create another employee based on the prototype
> const employee2 = EmployeePrototype.clone();
> employee2.fullName = "Bob Johnson";
> employee2.position = "Developer";
> employee2.salary = 60000;

> // Display employee information
> console.log("Employee 1:");
> employee1.displayInfo();
> console.log("\nEmployee 2:");
> employee2.displayInfo();

EmployeePrototype represents a prototype object for employees. It includes default properties such as fullName, position, and salary, as well as a method displayInfo() to display employee information.
The clone() method creates a new employee object based on the prototype.
We create instances of employees (employee1 and employee2) by cloning the prototype object and then customize their properties as needed.
Each employee instance inherits properties and methods from the prototype but can be customized independently.
This example demonstrates how the Prototype pattern can be used to create customizable employee objects based on a predefined prototype, enabling efficient creation of new employee instances with default properties and behaviors.

4. **Module Pattern:**
Specifically, the Module pattern facilitates the creation of modules, which are self-contained units of code that encapsulate related functionality. It promotes encapsulation, information hiding, and organization of code into discrete units, thereby improving modularity and maintainability.

Real-time example: Shopping Cart ModuleIn an e-commerce website, consider the shopping cart functionality. The shopping cart module encapsulates the logic for managing the items in the cart, handling addition, removal, and updating quantities. In this scenario:
The shopping cart module acts as a module using the Module pattern.
It encapsulates the data related to the items in the cart and exposes methods to manipulate the cart, such as adding items, removing items, updating quantities, and calculating the total.
Other parts of the application, such as the product page or the checkout page, can interact with the shopping cart module by calling its public methods.
The internal implementation details of the shopping cart module are hidden from other parts of the application, promoting encapsulation and modularity.
In both examples, the Observer pattern and the Module pattern help in organizing and managing the application's components, promoting maintainability, scalability, and separation of concerns.

>     const ShoppingCartModule = (() => {
>       // Private variables
>       let cart = [];

>      // Private methods
>      const calculateTotal = () => {
>        let total = 0;
>        cart.forEach(item => {
>          total += item.price * item.quantity;
>        });
>        return total;
>      };

>      // Public methods
>      return {
>        addItem: (product, quantity) => {
>          cart.push({ product, quantity });
>          console.log(`${quantity} ${product.name}(s) added to the cart.`);
>        },
>        removeItem: (index) => {
>          if (index >= 0 && index < cart.length) {
>            const removedItem = cart.splice(index, 1)[0];
>            console.log(`${removedItem.quantity} ${removedItem.product.name}(s) removed from the cart.`);
>          } else {
>            console.log("Invalid index.");
>          }
>        },
>        getCart: () => {
>          return cart;
>        },
>        getTotal: () => {
>          return calculateTotal();
>        }
>      };
>    })();

// Usage
>    ShoppingCartModule.addItem({ name: "Laptop", price: 1000 }, 2);
>     ShoppingCartModule.addItem({ name: "Phone", price: 500 }, 1);
>     console.log("Current Cart:", ShoppingCartModule.getCart());
>     console.log("Total:", ShoppingCartModule.getTotal());
>     ShoppingCartModule.removeItem(0);
>     console.log("Updated Cart:", ShoppingCartModule.getCart());
>     console.log("Total:", ShoppingCartModule.getTotal());

In this example:

We create a ShoppingCartModule using an Immediately Invoked Function Expression (IIFE) to encapsulate the module's functionality.
Inside the module, we have a private variable cart to store the items added to the shopping cart.
We define private methods such as calculateTotal to calculate the total price of items in the cart.
Public methods like addItem, removeItem, getCart, and getTotal are returned from the module, allowing external code to interact with the shopping cart.
External code can use the addItem method to add items to the cart, removeItem method to remove items by index, getCart method to retrieve the current cart items, and getTotal method to get the total price of items in the cart.
This Shopping Cart Module demonstrates how the Module pattern can be used to encapsulate related functionality, promote information hiding, and provide a clean and organized way to manage shopping cart operations in a JavaScript application.

2.** Structural patterns** are those that help solve problems around managing the structure of JavaScript objects. These problems include creating a relationship between two unlike objects.

Example:
1. Facade - The facade design pattern aims to simplify interaction with multiple components by creating a single API. Concealing the underlying interactions makes code more readable. The facade pattern can also assist in grouping generic functionalities into a more specific context, and is especially useful for complex systems with patterns of interaction

Suppose we have an API that contains get, post, and delete methods:

> class FacadeAPI {
>    constructor() { ... }
>   
>    get() { ... }
>    post() { ... }
>    delete() { ... }
> }

> Now we’ll finish implementing this facade pattern example:

> import { useState, useEffect } from 'react';

> const Facade = () => {
>    const [data, setData] = useState([]);

>    useEffect(()=>{
>        // Get data from API.
>        const response = axios.get('/getData');
>        setData(response.data)
>    }, [])

>    // Posting data.
>    const addData = (newData) => {
>        setData([...data, newData]);
>    }

>    // Using remove/delete API.
>    const removeData = (dataId) =>  { 
>       // ...logic here...
>    }

>    return (
>        <div>
>            <button onClick={addData}>Add data</button>
>            {data.map(item=>{
>                   <>
>                 <h2 key={item.id}>{item.id}</h2> 
>                 <button onClick={() => removeData(item.id)}>Remove data</button>
>               </>
>            })}
>        </div>
>    );
> };

> export default Facade

Note one important limitation of the facade pattern: A subset of the client base requires a streamlined interface to achieve the overall functionality of a complex subsystem.

2. **Behavioral patterns** are those that help solve problems around mu
   this.baseDocument = baseDocumentlti-threading and multitasking. These problems could entail maintaining an active object among multiple available objects. 

State Design Pattern - The state design pattern is commonly used to add basic units of encapsulation (states) in component programming.

A real-world example of applying the State Design Pattern in a React application could be a simple audio player component that transitions between different playback states: playing, paused, and stopped.

Let's implement this:
jsx
Copy code
> import React, { useState } from 'react';

> // Interface defining the state
> class AudioPlayerState {
>     play() {
>         throw new Error('Method "play()" must be implemented');
>     }

>     pause() {
>         throw new Error('Method "pause()" must be implemented');
>     }

>     stop() {
>         throw new Error('Method "stop()" must be implemented');
>     }
> }

> // Concrete state classes
> class PlayingState extends AudioPlayerState {
>     play() {
>         console.log('Already playing...');
>     }

>     pause() {
>         console.log('Pausing playback...');
>         return new PausedState();
>     }

>     stop() {
>         console.log('Stopping playback...');
>         return new StoppedState();
>     }
> }

> class PausedState extends AudioPlayerState {
>     play() {
>         console.log('Resuming playback...');
>         return new PlayingState();
>     }

>     pause() {
>         console.log('Already paused...');
>     }

>     stop() {
>         console.log('Stopping playback...');
>         return new StoppedState();
>     }
> }

> class StoppedState extends AudioPlayerState {
>     play() {
>         console.log('Starting playback...');
>         return new PlayingState();
>     }

>     pause() {
>         console.log('Cannot pause, playback is stopped.');
>     }

>     stop() {
>         console.log('Already stopped...');
>     }
> }

> // Audio player component
> const AudioPlayer = () => {
>     const [currentState, setCurrentState] = useState(new StoppedState());

>     const play = () => {
>         setCurrentState((prevState) => prevState.play());
>     };

>     const pause = () => {
>         setCurrentState((prevState) => prevState.pause());
>     };

>     const stop = () => {
>         setCurrentState((prevState) => prevState.stop());
>     };

>     return (
>         <div>
>             <h1>Audio Player</h1>
>             <button onClick={play}>Play</button>
>             <button onClick={pause}>Pause</button>
>             <button onClick={stop}>Stop</button>
>             <p>Current State: {currentState.constructor.name}</p>
>         </div>
>     );
> };

> export default AudioPlayer;
In this example:

We define a AudioPlayerState interface that defines methods for play(), pause(), and stop().
We create concrete state classes (PlayingState, PausedState, StoppedState) that implement these methods to transition between playback states.
The AudioPlayer component maintains the current state using React's useState hook and triggers state transitions by calling the appropriate methods on the current state object.
The component renders buttons for controlling playback (play, pause, stop) and displays the current state of the audio player.
This example demonstrates how you can implement the State Design Pattern in a React application to manage complex state transitions in a structured and object-oriented manner, making it easier to maintain and extend the application.

**Observer Pattern:**
The Observer pattern falls under the category of behavioral design patterns. Behavioral design patterns focus on how objects interact with each other and how the responsibilities are distributed among them.

Specifically, the Observer pattern defines a one-to-many dependency between objects so that when one object (the subject or observable) changes state, all its dependents (observers) are notified and updated automatically. This pattern is used to establish communication between objects in a loosely coupled manner, allowing for better scalability and maintainability of the codebase.

Real-time example: Chat Application In a chat application, consider a scenario where multiple users are participating in a group chat. Each user's message input can be considered an observable (subject). Other users who are part of the chat group can be observers. When one user sends a message, all other users in the group should receive the message in real-time. In this scenario:
The chat server acts as the subject.
Each user's chat client acts as an observer.
When a user sends a message, the server notifies all other connected clients, triggering an update to display the new message in real-time.

4. **Architectural patters** are those that help solve problems around software design in a broad sense. Generally related to how to design your system and ensure high availability, mitigate risks and avoid performance bottlenecks
Examples are MVC and MVVM

References - https://kinsta.com/blog/javascript-design-patterns/   
https://www.toptal.com/react/react-design-patterns-and-best-practices 
https://www.youtube.com/watch?v=iOSKV2rmj-A  tutorial 




