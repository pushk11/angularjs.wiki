## New to Angularjs?
no problem, this article will guide you how to get started on Angularjs.

### What is Angularjs?
* A JavaScript framework for creating dynamic web applications
* An open-source web application framework, maintained by Google and community
* Assists with creating single-page applications that only require HTML, CSS, and JavaScript on the client side
* Its goal is to augment web applications with model–view–controller (MVC) capability, in an effort to make both development and testing easier
* Open Source 
  1. GitHub: https://github.com/angular/angular.js
  2. MIT License
* Uses jQuery
    jQuery 1.10.2  or above

## Features
* Awesome Two Ways Data Binding -Data-binding in Angular apps is the automatic synchronization of data between the model and view components. The way that Angular implements data-binding lets you treat the model as the single-source-of-truth in your application.
https://docs.angularjs.org/guide/databinding
* Supports Model View Controller (MVC) - Model is nothing but the data, View is presentation layer i.e how to present data to the user and Controller controls the behavior of Model and View.
* Filters - A filter formats the value of an expression for display to the user.
https://docs.angularjs.org/api/ng/filter/filter
* Modules - Modules can be used to separate the application into parts. Application module can include the other modules by listing them as dependencies.
https://docs.angularjs.org/guide/module
* Routing - AngularJS routes enable you to create different URLs for different content in your application. Having different URLs for different content enables the user to bookmark URLs to specific content, and send those URLs to friends etc. In AngularJS each such bookmarkable URL is called a route.
http://tutorials.jenkov.com/angularjs/routes.html
https://docs.angularjs.org/tutorial/step_07
* Controller - In Angular, a Controller is a JavaScript constructor function that is used to augment the Angular Scope. When a Controller is attached to the DOM via the ng-controller directive, Angular will instantiate a new Controller object, using the specified Controller's constructor function. A new child scope will be available as an injectable parameter to the Controller's constructor function as $scope. https://docs.angularjs.org/guide/controller
* Directives - Directives in Angularjs is to change the behavior of DOM. Some in-built but useful directives are ng-app, ng-controller, ng-bind, ng-view, ng-repeat, ng-model, ng-class, ng-show, ng-hide etc. You can create your own custom directives as well. 
https://docs.angularjs.org/guide/directive
* $Scope Object - scope is an object that refers to the application model. https://docs.angularjs.org/guide/scope

## Example
Please open the Code base here https://github.com/pushk11/angularjs and download the code base and run it in the web browser.

In index.html file, the ng-view directive is responsible to show the result complied by Angular code.
> < div ng-view > < / div > <br><br>
In app.js file, name of module is 'mainModule' and in square brackets [], we add all the dependencies for the module. ngRoute is one of the dependencies which is responsible for working of all possible URLs.
<br>
`var app = angular.module('mainModule',['ngRoute']);`
`app.config(['$routeProvider',function($routeProvider) {`
	  `$routeProvider.when('/demo', {`
			`templateUrl: 'views/demo.html'`
		`})`
		`.otherwise({redirectTo: '/demo'});`
	  
	`}]);`

<br><br>
The code above guides you how to do routing of URLs. When you try to access <path>/angularjs/index.html#/demo URL in web browser then, angular looks into config for routing of URLs as shown above in the code.
<br>
.otherwise is default case.
<br>
`templateUrl: 'views/demo.html'`
templateUrl will look for the template file as per the path set above. 
<br><br>
`app.controller("demoController1", ['$scope', function($scope) {`

	`$scope.areaOne = "Search Keyword";`
	`$scope.arr = [{"Name" : "Tom", "Age" : "24"}, {"Name" : "Jony", "Age" : "24"}, {"Name" : "Jack", "Age" : "24"}, {"Name" : "Sony", "Age" : "35"}, {"Name" : "Giny", "Age" : "47"}, {"Name" : "Puma", "Age" : "44"}];`
	
`}]);`

<br><br>
In the code above, the controller which controls the behavior in View using ng-controller directive in template demo.html. Here is the code below which is affected by the controller "demoController1"
<br><br>
`<div class="container" ng-controller="demoController1">`
		`<div style="color:red">{{areaOne}}</div>`
		`<div><input type="text" ng-model="searchText" /></div>`
		
		`<table border="5" style="padding:2;width:400px;">`
			`<tr>`
				`<th>Name</td>`
				`<th>Age</td>`
			`</tr>`

			`<tr ng-repeat="v in arr | filter:searchText">`
				`<td>{{v.Name}}</td>`
				`<td>{{v.Age}}</td>`
			`</tr>`
		`</table>`
	`</div>`

<br>
{{}} is called Angularjs expression. In controller, we have initialized this $scope.areaOne variable and same is evaluated using angularjs expression as {{areaOne}}. In angular, you have to use $scope object to interact with View. Also, you see in controller, we have $scope.arr array object which has data to be viewed in demo. Angular provides ng-repeat directive to iterate array (like for loop in Java, PHP, Java Script etc) as shown above (for more info about ng-repeat - https://docs.angularjs.org/api/ng/directive/ngRepeat).
<br>
ng-repeat directive repeats the html element itself. It means that if you have used ng-repeat in div element, then it will repeat same < div > till the end of array length.

<br>
ng-model="searchText" is being used in Filtering. Whatever you input in searchText model, it will search in $scope.arr array object and will narrow down the list instantly.

I hope you might have got an idea by now how to get started.

Further, you can learn on Forms in Angularjs using https://docs.angularjs.org/guide/forms and use AJAX https://docs.angularjs.org/api/ng/service/$http. For Ajax, you will have to use $http in-built object of Angularjs.

<br>
### Important Links:<br>
Must watch 20 minutes video on Angularjs. https://www.youtube.com/watch?v=tnXO-i7944M<br>
Must read to understand the Angularjs Architecture http://www.slideshare.net/EyalV/angularjs-architecture





