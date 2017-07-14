## Syntax
```
ngDexie.reopen(function(db){});
```
## Return
promise

## Description
This will close the database, call the given function with an closed db as parameter and then open the database. The promise will be resolved when the database is open again.

## Example
```javascript
ngDexie.reopen(function(db) {
  console.log("database is closed");
}).then(function(){
  console.log("database is open again");
});
```