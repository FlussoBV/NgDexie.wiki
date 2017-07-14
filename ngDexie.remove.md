## Syntax
```
ngDexie.remove(storename, key);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|storename|objectstore name|
|key   |primary key|

## Return
Promise which will resolve when the object is removed from the objectstore

## Description
Remove an object from the objectstore. The promise will be rejected if there was an error.

## Example
```javascript
var note = {id:1, title:'just an title', action: 'create more documentation' };

ngDexie.remove('mynotes', 1).then(function(){
  alert('Removed my note');
});
```

## Note
This function was called remove instead of delete as used by dexie. Delete is a keyword in javascript and i don't want to use keywords as function names.