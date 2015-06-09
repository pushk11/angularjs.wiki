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

# Delete object attribute reference
Delete keyword does not delete the variable but the attribute reference.

`var carName = {x: "TATA", y : "Nestle"};`

`delete(carName.x); // TATA will be deleted`

`alert(carName.x); // will show Undefined`

However, it will not delete the variable.

`var carName = {x: "TATA", y : "Nestle"};`

`delete(carName);`

`alert(carName.x);`


 