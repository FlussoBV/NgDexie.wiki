# The NgDexie Quickstart

In this quick start we assume you are using bower to install JavaScript libraries. If you don't use bower then you have to manually copy the needed JavaScript files.

This component can only run in angular. If you don't have an angular project then please use the [dexie.js](https://github.com/dfahlander/Dexie.js) library without this wrapper.

## Install NgDexie
To start using NgDexie you will need to install it with bower:
```
bower install ng-dexie --save
```
This will install the ng-dexie library, but also the dexie.js library.
At the moment there is a small problem with the dexie.js library as it installs the minified source. We can fix this for now by editing the bower.json. Look for the line:
```
"main": "dist/latest/Dexie.min.js",
```
and change it into this:
```
"main": "dist/latest/Dexie.js",
```
Now `grunt build` will succeed.


## Initializing
See the below example.

```javascript
angular.module('yourApp', ['ngdexie', 'ngdexie.sync'])
    .config(function(ngDexieProvider){
        ngDexieProvider.setOptions({name: 'databaseName', debug: false});
        ngDexieProvider.setConfiguration(function (db) {
            db.version(1).stores({
                notes: "++id,title",
            });
            db.on('error', function (err) {
                // Catch all uncatched DB-related errors and exceptions
                console.error("db error err=" + err);
            });
    });
```
During the module configuration phase, we need to configure the database. There are 2 properties for this:
* ngDexieProvider.setOptions for setting the database name and to set debug to true;
* mgDexieProvider.setConfiguration handles a function to coonfigure your datbase see Dexe.Js for more information.

All `db` calls like [db.version](https://github.com/dfahlander/Dexie.js/wiki/Dexie.version%28%29) and [db.on](https://github.com/dfahlander/Dexie.js/wiki/Dexie.on%28%29) are straight on the Dexie object so see the dexiejs [documentation](https://github.com/dfahlander/Dexie.js/wiki/Dexie).

Now you are able to use ngDexie in your controllers!


See the [api](https://github.com/FlussoBV/NgDexie/wiki/API) for more information.


