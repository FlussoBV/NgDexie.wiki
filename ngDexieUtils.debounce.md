## Syntax
```
ngDexieUtils.debounce(func, wait, immediate);
```
## Parameters
|parameter|description|
| ------  | --------- | 
|func   |the function handler which will be called|
|wait   |timeout in milliseconds before calling the function|
|immediate   |immediate call the function|

## Return
Wrapper function which needs to be called and contains the debounce effect

## Description
Sometimes functions are called many times, but only need to be executed once. Like with keystrokes and other input devices. This function will return a wrapper function which will handle the debounce.

## Example
```javascript
var debounceFunc = ngDexieUtils.debounce(function (storeName, newVal) {
    ngDexie.put(storeName, newVal);
}, 1000); // only commit stuff after 1 second

debounceFunc(storeName, newVal);
```