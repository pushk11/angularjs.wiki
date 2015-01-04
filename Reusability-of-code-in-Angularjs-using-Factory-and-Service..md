I hope that you have already read my previous wiki "How to Get Started with Angularjs" https://github.com/pushk11/angularjs/wiki/How-to-Get-Started-with-Angularjs.
In this wiki, you will learn how to use Service and Factory in Angularjs. We can put the common functionality all together in either Factory or Service as per need, further, you can add them as dependency in Angular Module. (Ref. URL for Angular Factory https://docs.angularjs.org/guide/providers and Angular Service https://docs.angularjs.org/guide/services)

### Please download the complete code from here. https://github.com/pushk11/angularjs

In common_modules.js file, I have used $http in-built service as custom service "httpService" so that I can use this custom service in other modules wherever I need AJAX calls. As a developer, you will also like to control AJAX functionality from one place. 

`commonApp.service("httpService", ['$http', function(http) {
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
}]);`