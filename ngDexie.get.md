## Syntax
```
ngDexie.get(storename, id);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|storename|objectstore name|
|id|the primary key of the objectstore|


## Return
Promise with the requested object or null if not found

## Description
Retrieve an object from an objectstore


## Example
```javascript
var noteId = 1;

ngDexie.get('mynotes', noteId).then(function(data){
  alert('Retrieved my note with id ' + data.id);
});
```