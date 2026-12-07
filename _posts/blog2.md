# Understanding JavaScript Functions

<h2>Introduction</h2>
<break>
Javascript functions are a very important concept when you are starting to learn JavaScript.
<br>
Functions are a reusable block of code that are designed to perform a specific task without having to write it out multiple times. Programmers use functions because it makes the code easier to understand, reuse and organize. 
<br>
<br>
Functions are helpful mostly when working on a large projects because it allows you to put a complicated code all into one and reuse that multiple times. I specifically chose to write about JavaScript Functions because it has proven to be very helpful within codes and I can see how it will be helpful in the future, so it is one of my favorite functions(no pun intended) within JavaScript.

<h2>Example 1: Creating a Simple Function</h2>
First we will start with a basic function displaying a message toward the console saying Hello
<br>
<h5>javascript:
<br>
<h4> function helloMessage() { <br>
 console.log("Welcome to my JavaScript blog!");
}

helloMessage();

 </h4></h5>
<br>
Explanation:
<li>
function is the keyword used to create a function.
<li>
helloMessage is the name of the function
<li> The parentheses () are where parameters can be placed
<li> The curly brackets {} contain the instructions that the function performs
<li>console.log() is a defualt function in JavaScript that displays a message in the console
<li> welcomeMessage() calls the function and tells JavaScript to execute the code
<br>
<h5>console:</h5>
<h4>Welocme to my JavaScript blog!</h4>
<h3>Why does this happen?</h3>

When JavaScript reads helloMessage(), it executes the instructions within the function. The console.log() statement displays the hello message within the console.
<br>
This specific example demonstrates how functions let us reuse code when we need it

<h2>Example 2: Functions with Parameters</h2>
Next, We will go through parameters which also sends messages to the function. This allows us to create functions that work with different values.
<br>
<h5>javascript:
<br>
<h4> function greetUser(name) { <br>
  console.log("Hello, " + name + "! Welcome!");
}

greetUser("Alex");
greetUser("Jordan");
greetUser("Taylor");

 </h4></h5>
<br>
Explanation:
<li>
greetUser is the function name.
<li>
name is a parameter that receives information.
<li> console.log() displays a personalized greeting.
<li> The function calls pass different arguments into the function.

<br>
<h5>console:</h5>
<h4>Hello, Alex! Welcome!<br>
Hello, Jordan! Welcome!<br>
Hello, Taylor! Welcome!</h4>

<h3>Why does this happen?</h3>

Each time we call the function, JavaScript assigns the provided argument to the name parameter.

For example, when we write greetUser("Alex"), the parameter name receives the value "Alex".

This makes the function reusable because we can provide different names without rewriting the function.

<h2>Example 3: Function that returns values</h2>
Lastly, We will go through how to return a value within a function. It allows a function to calculate something and send a result back to the code that called it.
<br>
<h5>javascript:
<br>
<h4> function calculateTotal(price, tax) { <br>
   let total = price + tax;
    return total;
}

let finalPrice = calculateTotal(20, 5);

console.log("The final price is: $" + finalPrice);

 </h4></h5>
<br>
Explanation:
<li>
calculateTotal is the function name.
<li>
price and tax are parameters.
<li> let total creates a variable that stores the sum of the two values.
<li> return total sends the calculated result back to the caller.
<li> finalPrice stores the returned value.
<li> console.log() displays the final result.
<br>
<h5>console:</h5>
<h4>The final price is: $25</h4>

<h3>Why does this happen?</h3>

When we call calculateTotal(20, 5), JavaScript assigns 20 to price and 5 to tax.

The function adds both numbers together:

20 + 5 = 25

The return statement sends 25 back to the variable finalPrice, which is then displayed in the console.

This example shows how functions can perform calculations and provide results that can be used elsewhere in a program.

<h2>Common Mistake: Forgetting to Call a Function</h2>

A common beginner mistake is creating a function but forgetting to call it.
<br>
For Example:
<h5>javascript:</h5>
<h4>function sayHello() {

    console.log("Hello, world!");
}</h4>
<h5>console:</h5>
<h4> (No output) </h4>
<h3>Why is this a mistake?</h3>

Although we created the function, JavaScript does not automatically execute its instructions just because the function exists.

We need to call the function to make it run.

<h2> How to fix it </h2>

<h5>javascript:</h5>
<h4>function sayHello() {

    console.log("Hello, world!");

}
<br>sayHello()</h4>
<h5>console:</h5>
<h4> Hello, world! </h4>

By adding sayHello(), we tell JavaScript to execute the function.

This is an important detail to remember when working with functions.

<h1>Conclusion</h1>
Learning about JavaScript functions has helped me understand how programmers organize and reuse code. I learned how to create a basic function, pass information using parameters, and return values using the return statement.
<br>
I also learned that defining a function does not automatically execute it. We must call the function whenever we want its instructions to run.

Overall, functions are an important part of JavaScript because they make programs more organized, reusable, and easier to maintain. As I continue learning JavaScript, I know these skills will help me write cleaner code, solve problems more efficiently, and will help me build more advanced projects in the future especially going into our capstone project.



