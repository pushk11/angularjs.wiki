I hope that you have already read my previous wiki "How to Get Started with Angularjs" https://github.com/pushk11/angularjs/wiki/How-to-Get-Started-with-Angularjs.

In this wiki, you will learn how to use Service and Factory in Angularjs. We can put the common functionality all together in either Factory or Service as per need, further, you can add them as dependency in Angular Module. 

(Ref. URL for Angular Factory https://docs.angularjs.org/guide/providers and Angular Service https://docs.angularjs.org/guide/services)

### Please download the complete code from here. https://github.com/pushk11/angularjs
# Angularjs Service

In common_modules.js file, I have used $http in-built service as custom service "httpService" so that I can use this custom service in other modules wherever I need AJAX calls. As a developer, you will also like to control AJAX functionality from one place. 

`
commonApp.service("httpService", ['$http', function(http) {

		this.send = function(url,data,callback) {

			http({

				method:'POST',
				cache: false,
				url : url,
				headers: {'Content-Type': 'application/x-www-form-urlencoded'},
				data : data,
				timeout : 30000
			})

			.success(function(data, status, headers, config){
				try{
					callback.success(data);
				}catch(e){
					callback.exception(e, data);
				}
				
			})

			.error(function(data, status, headers, config){
				try {
					callback.failure(data);
				}catch(e) {
					callback.exception(e, data);
				}
			});

		};
}]);
`

To use Common Module, I have added the reference in app.js as dependency.

`var app = angular.module('mainModule',['ngRoute','commonModule']);`

Set the dependency of httpService in Controller like below.

`app.controller("demoController1", ['$scope', 'displayDate', 'httpService', function($scope, displayDate, http) {`

Now make http call like below.

define callback first like below.
`
var callback = {
		success: function(response) {
			$scope.arr = response;
		},
		failure: function(response) {
			$scope.error = "Error Occured!!";
			console.log(response);
		},
		exception : function(e, data){
			console.log('Exception catched' + e);
			$scope.error = "Exception: " + e;
		}
	};
`

`
var url = ""; // set Server URL
var data = {}; // post data
//console.log(jQuery.param(data)); // jQuery.param will create Query String
http.send(url, jQuery.param(data), callback );`

# Angularjs Factory
In common_modules.js, please look at the code below.

`
commonApp.factory("displayDate", [ '$http', function($http) {
	return {
		formatDate: function(dateStr) {
			// format date code goes here
			var formattedDate = dateStr;
			return "Today's Date: " + formattedDate;
		},
	}
}]);
`

Set the dependency of displayDate factory in Controller like below.

`
app.controller("demoController1", ['$scope', 'displayDate', 'httpService', function($scope, displayDate, http) {
`


In controller, you can call it like below.

`
$scope.todayDate = displayDate.formatDate(new Date());
`


***

