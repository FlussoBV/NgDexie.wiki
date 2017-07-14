## Syntax
```
ngDexie.put(storename, object);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|storename|objectstore name|
|object   |object that will be saved into the objectstore|

## Return
Promise which will resolve when the object is saved to the objectstore

## Description
Save an object to the objectstore. If the object does not exist it will be added.

## Example
```javascript
var note = {id:1, title:'just an title', action: 'create more documentation' };

ngDexie.put('mynotes', note).then(function(){
  alert('Saved my note');
});
```