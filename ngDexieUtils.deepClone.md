## Syntax
```
ngDexieUtils.deepClone(value);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|value|object with some json content|


## Return
cloned object

## Description
This will use [Dexie.deepClone]{https://github.com/dfahlander/Dexie.js/wiki/Dexie.deepClone%28%29} to clone the object. And removes $$hashKey from the clone if it exists.

##Example
```javascript
var note = {id:1, title:'just an title', action: 'create more documentation' };
var note2 = ngDexieUtils.deepClone(note);
```