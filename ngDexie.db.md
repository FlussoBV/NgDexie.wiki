##Syntax
```
var db = ngDexie.db;
```
##Return
Dexie class

##Description
This will returns the Dexie db class. Which can be used to do many cool things.
Be aware dat the promises returned by the Dexie class are out off scope for angular.
So you so should problaby use `$scope.$apply` if you do not get the results expected.

##Example
```javascript
$scope.myNotesOrderByTitle = [];
ngDexie.db.mynotes.orderBy(title).toArray().then(function(data){
  $scope.$apply(function(){
    $scope.myNotesOrderByTitle = data;
  });
});
```