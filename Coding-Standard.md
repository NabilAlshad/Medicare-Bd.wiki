# Naming Conventions:
Always use the same naming convention for all your code. For example:
1.	Do use camelCasing for variables, function names and function argument names;
2.	Do use PascalCasing for global variables;
3.	Do use UPPERCASE for constants (like PI);
4.	Do not use under_scores in variable, constants, function arguments or function names;
5.	Do not use hyphens in JavaScript names.
## Function Name:
Do use camelCasing for function names:
function helloWorld()	
{
}
## Variable Name:
Do use camelCase for identifier names (variables) and all names start with a letter.
### Example:
firstName = "Rahim";
lastName = "Rahman";
Global variables should be in all caps. (JavaScript does not have macros or constants, so there isn't much point in using all caps to signify features that JavaScript doesn't have.)
## function arguments and local variables:
Do use camelCasing for function arguments and local variables
### Example:
function hello(isShow)	
{
}

firstName = "John";
lastName = "Doe";

price = 19.90;
discount = 0.10;

fullPrice = price * 100 / discount;
Note: Don't start names with a $ sign. It will put you in conflict with many JavaScript library names.
## Spaces Around Operators
Always put spaces around operators ( = + / * ), and after commas:
### Examples:
var x = y + z;
var values = ["Volvo", "Saab", "Fiat"];
## Code Indentation
Always use 4 spaces for indentation of code blocks:
Functions:
function ToCelsius (fahrenheit) {
    return (5/9) * (fahrenheit-32);
}
## Line Length < 80
For readability, avoid lines longer than 80 characters.
If a JavaScript statement does not fit on one line, the best place to break it, is is after an operator or a comma.
### Example:
document.getElementById("demo").innerHTML =
"Hello Dolly.";
## Arrays 
Creating arrays in JavaScript should be done using the shorthand [] constructor rather than the new Array() notation.

### Example:
 
Var myArray = [];

We can initialize an array during construction:
### Example:
var myArray = [1, ‘WordPress’ , 2, ‘Blog’ ];
## Functions
### Function and method names

Function names should begin with the name of the module or theme declaring the function, so as to avoid name collisions.
### Example:
Drupal.behaviors.tableDrag = function (context) {
  Object.keys(Drupal.settings.tableDrag).forEach(function (base) {
    $('#' + base).once('tabledrag', addBehavior);
  });
};


