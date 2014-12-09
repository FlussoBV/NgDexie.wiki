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
angular.module('yourApp', ['idb.utils'])
    .run(function ($http, $rootScope, $log, ngDexie) {
            // This function can be used to configure the database and sync
            var configuration = function(db){
                db.version(1).stores({
                    mytable: "id", 
                });
                db.on('error', function (err) {
                    // Catch all uncatched DB-related errors and exceptions
                    $log.error("db error", err);
                });
            };

            // Initialize :: Dexie
            ngDexie.init("mydatabase", configuration, false).then(function(){
                $log.debug("APPJS :: database open");
            });
    });
```
In this code we first create an function called `configuration` which will be used to initialize the Dexie library. In this code we have an handle to an closed Dexie object called `db`. All `db` calls like [db.version](https://github.com/dfahlander/Dexie.js/wiki/Dexie.version%28%29) and [db.on](https://github.com/dfahlander/Dexie.js/wiki/Dexie.on%28%29) are straight on the Dexie object so see the dexiejs [documentation](https://github.com/dfahlander/Dexie.js/wiki/Dexie).  

The most important line is the `ngDexie.init` call. This will initialize ngDexie and DexieJs. Check the api documentation for the exact parameter usage. But you specify the datatabase name, configuration function and if we are in debug mode. The init returns an promise which can be used to do things when the database is open.

Now you are able to use ngDexie in your controllers!

See the api for more information


