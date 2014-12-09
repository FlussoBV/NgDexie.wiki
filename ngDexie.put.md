##Syntax
```
ngDexie.put(storename, object);
```
##Parameters
|parameter|description|
| ------  | --------- | 
|storename|this is the name off the table|
|object   |object that will be saved to the database|

##Return
Promise which will resolve when the object is saved to the database

##Description
Save an object to the database. If the object does not exist it will be added.

##Example
```javascript
var note = {id:1, title:'just an title', action: 'create more documentation' };

ngDexie.put('mynotes', note).then(function(){
  alert('Saved my note');
});
```