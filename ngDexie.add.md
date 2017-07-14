## Syntax
```
ngDexie.add(storename, object);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|storename|objectstore name|
|object   |object that will be saved into the objectstore|

## Return
Promise which will resolve when the object is saved to the objectstore

## Description
Save an object to the objectstore. If the object already exist it will throw an error.

## Example
```javascript
var note = {id:1, title:'just an title', action: 'create more documentation' };

ngDexie.add('mynotes', note).then(function(){
  alert('Saved my note');
});
```