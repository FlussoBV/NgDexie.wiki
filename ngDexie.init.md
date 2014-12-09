##Syntax
```
ngDexie.init(databasename, fnConfiguration, debug);
```
##Parameters
|parameter|description|
| ------  | --------- | 
|databasename|Database name|
|fnConfiguration|configuration function|
|debug| true/false|


##Return
Promise which will be run when the database is opened

##Description
Will initialize ngDexie and the database. The configuarion function is mandatory. You need to use it for your database definition. The configuration will recieve the Dexie object for initialization while the database is still closed. When debug is true then the database will be deleted before opening it and there will be more logging.


##Example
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