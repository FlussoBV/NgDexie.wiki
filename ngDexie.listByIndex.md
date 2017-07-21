## Syntax
```
ngDexie.listByIndex(storename, index, value);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|storename|objectstore name|
|index| index name|
|value| index value|


## Return
Promise with the requested objects or null if not found

## Description
Retrieve objects from an objectstore using the index


## Example
```javascript
var noteId = 1;

ngDexie.listByIndex('mynotes', 'tag', 'test').then(function(data){
  alert('Retrieved note with tag count: ' + data.length);
});
```