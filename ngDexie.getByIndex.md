## Syntax
```
ngDexie.getByIndex(storename, index, value);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|storename|objectstore name|
|index| index name|
|value| index value|


## Return
Promise with the requested object or null if not found

## Description
Retrieve an object from an objectstore using an index. If more then one object is found the first one will be returned.


## Example
```javascript
var noteId = 1;

ngDexie.getByIndex('mynotes', 'title', 'the title off the node').then(function(data){
  alert('Retrieved my note with id ' + data.id);
});
```