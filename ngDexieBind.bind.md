## Syntax
```
ngDexieBind.bind(scope, property, storename, primarykey);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|scope      |The scope which will hold the property name|
|property   |The name off the property on the scope|
|storename  |Name of the indexedDb storename|
|primarykey |The primary key of the object searched in the storename|

## Return
Nothing

## Description
When you bind a property on the scope it will read the object from the store and puts its result in the property on the scope. It will watch this item for changes and will automaticly save the changed object into the database.

## Example
```javascript
ngDexieBind.bind($scope, 'data.item', 'notes', 3)
```