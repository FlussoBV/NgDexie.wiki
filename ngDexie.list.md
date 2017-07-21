## Syntax
```
ngDexie.list(storename);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|storename|objectstore name|


## Return
Promise with the requested array

## Description
Retrieve all objects from an objectstore


## Example
```javascript

ngDexie.list('mynotes').then(function(data){
  alert('Retrieved all my notes count: ' + data.length);
});
```