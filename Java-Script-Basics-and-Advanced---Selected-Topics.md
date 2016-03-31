#ECMA Script 6 - Default Values for Function Parameters

In ECMA Script 6, you will be able to set default values in function parameters like below, in ECMA Script 5, it was not available

ECMA Script 6- Example
`function f (x, y = 7, z = 42) `
`{ `
  `return x + y + z `
`}`

ECMA Script 5- Example

`function f (x, y, z) { `
 `if (y === undefined) y = 7; `
 `if (z === undefined) z = 42; `
 `return x + y + z; `
`};`

# Arrow functions in ECMAScript 6

* older way 

`var a = function(x) { return x+5;}`

* Arrow function ES6

`var a = x => x+5;`

[More on Arrow Functions](http://www.javascriptkit.com/javatutors/javascriptarrowfunctions2.shtml)
Note: Arrow function code works in Firefox not in Chrome.

http://es6-features.org/#DefaultParameterValues

# Angularjs File Upload
* You need to create a custom Angularjs Directive using Element Attribute like below.

`
.directive('fileModel', ['$parse', function ($parse) {`
  
`return {`
 `restrict: 'A',`

            `link: function(scope, element, attrs) {`

                `var model = $parse(attrs.fileModel);`

                `var modelSetter = model.assign;`
                
                element.bind('change', function(){
                    scope.$apply(function(){
                        modelSetter(scope, element[0].files[0]);
                    });
                });
            }
        };
    }]);


*  You need to add Form Input file field as below.

`<input type="file" name="myFile" file-model="myFile" />`

* Make AJAX call to post data and let Browser decide on Content-type. We will set the header Content-type: undefined. We will be using FormData javascript object to handle form fields.

`var fd = new FormData();`

`fd.append('myFile', $scope.myFile); // it will point to file-model`

`// fd.append('otherFormField', $scope.otherFormField); // you can add other form fields `

`$http.post('fileupload.php', fd, {`

                    `transformRequest: angular.identity,`

                    `headers: {'Content-Type': undefined}`

                `})`
`.success(function(){`
        `})`
        `.error(function(){`
        `});`

# JQuery File Upload

`var fd = new FormData();    `

`fd.append( 'file', input.files[0] );`


`$.ajax({`

  `url: 'http://www.yourdomain.com/fileupload.php',`

  `data: fd,`

  `processData: false,`

  `contentType: false,`

  `type: 'POST',`

  `success: function(data){`

    `alert(data);`

  `}`

`});`
# Closure
A closure is a function which has access to parent scope like below.

`var closure = function(x) {`

    `var n = 5; // parent scope`

    `var cal = function(m) { // child scope`

       `//child has access to parent scope`

        `return n*m;`

    `}`

    `return cal(x);    `

`}`

`var k = closure(10);`

`alert(k);`


# Delete keyword
Delete keyword does not delete the variable but deletes the property.

`var carName = {x: "TATA", y : "Nestle"};`

`delete(carName.x); // TATA will be deleted`

`alert(carName.x); // will show Undefined`

However, it will not delete the variable.

`var carName = {x: "TATA", y : "Nestle"};`

`delete(carName);`

`alert(carName.x);`

[More Info on Delete](g_b = 1; //create without var, g_b is a property  delete g_b; //return true console.log(g_b); //error, g_b is not defined)

# Use Strict

If you want all variables to be declared then use "use strict" mode. Javascript will throw Reference Error if variable exists without var keyword.

`"use strict";`

`v = 1; // will throw reference error`


# Try, Catch, Finally, Throw
 
* The try statement allows you to define a block of code to be tested for errors while it is being executed.
* The catch statement allows you to define a block of code to be executed, if an error occurs in the try block.
* The finally statement lets you execute code, after try and catch, regardless of the result. 
* The throw statement allows you to create a custom error.

`var b = '45rr';`

`try {`

    `if (isNaN(b)) {`

        `throw ' NOT numeric';`

    `}`

`} catch(err) {`

    `alert('the number is ' + err);`

`} finally {`

    `alert('I am finally');`

`}`

# JavaScript Hoisting
* In JavaScript, a variable can be declared after it has been used.
In other words; a variable can be used before it has been declared.

`x = 5; // Assign 5 to x`

`elem = document.getElementById("demo"); // Find an element`
 
`elem.innerHTML = x;                     // Display x in the element`

`var x; // Declare x`

# Two ways to access JSON object property

`var student = {'id' : 1, 'name' : 'PK'};`

`// Method 1 - to access json object property`

`alert(student.id);`

`// Method 2 - to access json object property`

`alert(student["id"]);`

# Local Storage

When building more complex JavaScript applications that run in a user’s browser it’s very useful to be able to store information in the browser, so that the information can be shared across different pages and browsing sessions.

In the recent past this would have only been possible with cookies - text files saved to a user’s computer - but the way of managing these with JavaScript was not good. Now there’s a new technology called local storage that does a similar thing, but with an easier-to-use interface.

`localStorage.setItem('user', JSON.stringify({`
    `username: 'htmldog',`
    `api_key: 'abc123xyz789'`
`}));`


`var user = JSON.parse(localStorage.getItem('user'));`

# this in javascript

We use _this _similar to the way we use pronouns in natural languages like English and French. We write, “John is running fast because he is trying to catch the train.” Note the use of the pronoun “he.” We could have written this: “John is running fast because John is trying to catch the train.” We don’t reuse “John” in this manner. In a similar graceful manner, in JavaScript, we use the _this_ keyword as a shortcut, a referent; it refers to an object; that is, the subject in context, or the subject of the executing code. Consider this example:

`var person = {`

    `firstName: "Penelope",`

    `lastName: "Barrymore",`

    `fullName: function () {`

        `​// Notice we use "this" just as we used "he" in the example sentence earlier?:​`

        `console.log(this.firstName + " " + this.lastName);`

    `​// We could have also written this:​​`

        `console.log(person.firstName + " " + person.lastName);`

    `}`

`}`