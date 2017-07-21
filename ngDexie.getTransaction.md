## Syntax
```
ngDexie.getTransaction(storeName, function(db){})
```
## Return
Promise

## Description
This can be helpfull if you want to handle some code in an transaction. The given function will receive the db object within an Dexie transaction opened in RW mode for the given storeName.

The returned promise can be used to detect when the transaction is done. Also an reject will be called if there was an error and the error will be given as parameter.

## Example
```javascript
$scope.myNotesOrderByTitle = [];
ngDexie.getTransaction('mynotes', function(db) {
  db.mynotes.put({id:1, title: 'mybook'});
}).then(
   function(){
     alert("Note saved");
   },
   function(err){
     console.log('error occured', err);
   }
);
```