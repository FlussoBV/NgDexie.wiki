## Syntax
```
ngDexieBind.unbind(scope, property);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|scope      |The scope which will hold the property name|
|property   |The name off the property on the scope|

## Return
Nothing

## Description
This will unbind the property from the scope. And it will no longer be watched.

## Example
```javascript
ngDexieBind.unbind($scope, 'data.item');
```