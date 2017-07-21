## Syntax
```
var db = ngDexie.db(function(db){}, doApply);
```
## Return
Dexie class

## Description
This will returns the Dexie db class. Which can be used to do many cool things.
Be aware dat the promises returned by the Dexie class are out off scope for angular.
So you so should problaby use `$scope.$apply` if you do not get the results expected.

Also you can use the parameters to use the db, which has a bit more isolated scope. The first parameter is an function which will receive the db as an parameter. doApply can be true or false. If true it will wrap the function in a `$scope.apply()`.

## Example
```javascript
// Using the result db
$scope.myNotesOrderByTitle = [];
ngDexie.getDb().mynotes.orderBy(title).toArray().then(function(data){
  $scope.$apply(function(){
    $scope.myNotesOrderByTitle = data;
  });
});

// Using the function
$scope.myNotesOrderByTitle = [];
ngDexie.getDb(function(db) {
  db.mynotes.orderBy(title).toArray().then(function(data){
    $scope.myNotesOrderByTitle = data;
  });
}, false); // false can be left away as it is the default
```