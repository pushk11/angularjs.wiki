# What are Directives?

At a high level, directives are markers on a DOM element (such as an attribute, element name, comment or CSS class) that tell AngularJS's HTML compiler ($compile) to attach a specified behavior to that DOM element or even transform the DOM element and its children.

Angular comes with a set of these directives built-in, like ngBind, ngModel, and ngClass. Much like you create controllers and services, you can create your own directives for Angular to use. When Angular bootstraps your application, the HTML compiler traverses the DOM matching directives against the DOM elements.

Ref URL: [Directive More Info](https://docs.angularjs.org/guide/directive)

# In-built Directives

* ng-app : The ngApp is a directive that designates the root element ($rootScope) of the application. Only one ng-app can be there per HTML document (To add multiple, use angular.boostrap). If you do not specify ng-app then angular compiler ($compile) will not compile HTML document, in other words, angular code will not work at all.

in js file:    `var app = angular.module('myFirstApp', []);`   
in template file:    `<html ng-app="myFirstApp">`   or     `<div ng-app="myFirstApp"></div>`   

* ng-view : ngView is a directive that complements the $route service by including the rendered template of the current route into the main layout (index.html) file. Every time the current route changes, the included view changes with it according to the configuration of the $route service.
    `<div ng-view></div>`   

* ng-model: The ngModel directive binds an input, select, textarea (or custom form control) to a property on the scope using NgModelController, which is created and exposed by this directive.

   in Template: ` <div ng-controller="myController"><input type="text" name="first_name" ng-model="first_name" />  {{first_name}} </div> `     
   in Js file angular controller: 
      `app.controller('myController', [$scope, function($scope) {`
           `console.log($scope.first_name);`
           `$scope.first_name='Tom';`
`}]);`

This is also called two ways binding. The first_name (Tom) is assigned from Controller to View and then from View (as soon as you type in first_name input box) to Controller.

* ng-bind: The ngBind attribute tells Angular to replace the text content of the specified HTML element with the value of a given expression, and to update the text content when the value of that expression changes.
     `<span>{{first_name}}</span>`      or      `<span ng-bind="first_name"></span>`      

It is preferable to use ngBind instead of {{ expression }} if a template is momentarily displayed by the browser in its raw state before Angular compiles it. Since ngBind is an element attribute, it makes the bindings invisible to the user while the page is loading. {{ expression }} will show how the value is being changed while compiling (like loading.. loaded) but ng-bind will show the final value (only loaded).

* ng-src:    `<img src="{{url}}" />`  will not work right but this will work `<img ng-src="{{url}}" />`. The reason is that ng-src will wait till $compile compiles the doc completely.

* ng-repeat: To render same html element till array length. `<div ng-repeat="(key, value) in myObj"> ... </div>`
        In Controller: `$scope.arr = [{name: "Tom"}, {name: "Smith"}, {name: "Adam"}];`     
      In Template: `<div ng-repeat="obj in arr">{{obj.name}}</div>`

* ng-if : if conditional `$scope.show_register_form = true;` `<div id="registerFormDiv" ng-if="show_register_form">form fields here</div>`. if show_register_form is true then only, registerFormDiv div will be shown.
* ng-show: `$scope.showIt= true;`    `<div ng-show="showIt">show me </div>`

* ng-hide: `$scope.hideIt= true;`    `<div ng-hide="hideIt">Hide me </div>`

* ng-include: `$scope.includeFooter = 'path/footer.html'; ` `<span ng-include="includeFooter"></span>`

[To know about other In-built Directives](https://docs.angularjs.org/api/ng/directive/ngList)

# Custom Directive

AngularJS directives are what controls the rendering of the HTML inside an AngularJS application.

### Directive Types

You can implement the following types of directives:

    Element directives
    Attribute directives
    CSS class directives
    Comment directives

### Creating Custom Directive
In JS file:     
`  myapp = angular.module("myapp", []);  `      
`   myapp.directive('div', function() {  `           
`  var directive = {};  `         
`  directive.restrict = 'E'; /* restrict this directive to elements */ `         

`    directive.template = "My first directive: {{textToInsert}}";   `       
`    return directive;  `      
`   });  `      
`    myapp.controller('MyController', [$scope, function($scope) { `
`       $scope.textToInsert = "Hi";`          
`  })    `   

In Template file:        
` <div ng-controller="MyController" > `      
    `<div>This div will be replaced</div>`      
`</div>`      

In the code above, The directive <div> will look for all the div elements inside HTML document and will replace the text inside from the directive. `<div>This div will be replaced</div>` will become `<div>My first directive: Hi</div>`        

***

In JS file:     
`  myapp = angular.module("myapp", []);  `      
`   myapp.directive('myDir', function() {  `           
`  var directive = {};  `         
`  directive.restrict = 'AE'; /* restrict this directive to elements */ `         

`    directive.template = "My first directive";   `       
`    return directive;  `      
`   });  `      
`    myapp.controller('MyController', [$scope, function($scope) { `
`       $scope.textToInsert = "Hi";`          
`  })    `   

In Template file:        
` <div ng-controller="MyController" > `      
    `<div>This div will be replaced</div>`      
`</div>`    

directive.restrict = 'E'; it applies to HTML element, if we specify directive.restrict = 'AE'; then it will be applied on element attribute. 

`<div my-dir>This will be replaced by MyDir</div>` will become `<div my-dir>My first directive</div>`


[To know more](http://tutorials.jenkov.com/angularjs/custom-directives.html)
