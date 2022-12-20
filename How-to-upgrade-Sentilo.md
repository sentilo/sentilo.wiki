# How to upgrade Sentilo

This page describe how to upgrade Sentilo to a new release. 

There are a few rules that you should keep in mind when upgrade Sentilo:
* Every release of Sentilo follows, as far as possible, the rules defined by the [Semantic versioning specification](http://semver.org/)  
* Our goal is that the REST API in every new minor release will be compatible with earlier versions of Sentilo belonging to the same major release. 

## Migrating from 1.9 to 2.0
As in previous versions, Sentilo release 2.0 adds some new features as well as fixes some minor bugs from previous releases ([changelog](https://github.com/sentilo/sentilo/commit/0a2c7c3e2282d03fafbe0bae55d70ad3ce9fc984))

For a successful upgrade of Sentilo **from release 1.9.0** you must take the following steps before you actually begin the build and deploy process of the new release. 

### Step 1: stop Sentilo
Completely stop your Sentilo platform: stop agents, API server (a.k.a PubSub server) and Tomcat server. 

### Step 2: take a backup from your backend
It is not mandatory, but it's best practice to ensure you have a backup of MongoDB & Redis in the event something goes wrong.

### Step 3: run backend migration scripts
Among the changes made in this release, there is a set of features that involves an upgrade of the data stored in MongoDB, Redis and Relational server, either due to the resolution of a bug or because it has changed the internal structure of a document.

Once downloaded the new release, you can find the migration scripts in your local directory: 

    /%sentilo_local_path%/scripts/upgrades/2.0/

where %sentilo_local_path% is the directory where you have downloaded and save the Sentilo code.

#### 3.1 Upgrade Redis
Before to run scripts to upgrade internal data stored in your Redis database, you must upgrade your Redis server to Redis 6.x (Sentilo v2.x uses Redis Streams and other features available only in Redis 6+). 

Once you have upgrade your Redis server to v6.x , you only need to run the following script:

    /%sentilo_local_path%/scripts/upgrades/2.0/redis/add_subs_registry.sh $REDIS_PORT $REDIS_PWD

#### 3.2 Upgrade MongoDB
Sentilo v2.x use features of MongoDB only avalilable when MongoDB is running in mode _replica set_ . So before to run script to upgrade internal data, you should run your MongoDB server in replica set mode ([here](https://www.mongodb.com/docs/v4.4/tutorial/convert-standalone-to-replica-set/) you can read how to convert a standalone instance to a replica set)

In a nutshell, you should

##### 3.2.1 Upgrade MongoDB configuration

In your MongoDB configuration file you should add
```yaml
replication:
   replSetName: "rs_sentilo" 
   enableMajorityReadConcern: true
...

security:
  ...
  keyFile: ${path-to-your-mongod.keyfile}
```

where ${path-to-your-mongod.keyfile} is where you've created your [mongod.keyfile](https://www.mongodb.com/docs/manual/tutorial/enforce-keyfile-access-control-in-existing-replica-set/#enforce-keyfile-access-control-on-existing-replica-set), which is mandatory when your run a _replica set_ instance with security enabled.
 
##### 3.2.2 Initialize replica set
Once configuration is modified, you should restart MongoDB server and initialize replica set. Here we show an example based on a mongodb instance with access control enabled:

```
~# mongo --port $MONGO_PORT
> use admin
> db.auth($ADMIN_USER,$ADMIN_PWD);
> rs.initiate();
```
where $ADMIN_USER and $ADMIN_PWD are the credentials of an admin user of your MongoDB instance (remember that Sentilo requires access control enabled in your MongoDB server)

Once replica set is enabled and configured, you should run the upgrade script located at:
```
    /%sentilo_local_path%/scripts/upgrades/2.0/mongodb/upgrade_2.0.js
```

To execute it you only need to run the following command from your command line:
```
    mongo –u sentilo –p sentilo sentilo  /%sentilo_local_path%/scripts/upgrades/2.0/mongodb/upgrade_2.0.js
```

Please keep in mind that the default Sentilo MongoDB settings, as defined in the  [Setup](http://www.sentilo.io/xwiki/bin/view/Sentilo.Community.Documentation/Setup#HMongoDBsettings) page, has been used to run the previous command. If you have modified these settings, be sure to make the appropriate changes to above command before running it.

#### 3.3 Upgrade relational tables
_**If you have not installed the relational agent, you can skip this step.**_

We have added new columns to all Sentilo tables, so to upgrade them you should execute the appropriate commands that you could find at the folder:

    /%sentilo_local_path%/Sentilo-agent-relational/src/main/resources/bd

Into this folder you will find scripts to execute the update for MySQL (_upgrade_script_mysql_200.sql_) and for Oracle (_upgrade_script_oracle_200.sql_).  


## Migrating from 1.8 to 1.9
As in previous versions, Sentilo release 1.9 adds some new features as well as fixes some minor bugs from previous releases ([changelog](https://github.com/sentilo/sentilo/commit/5d3f14614e32a0dcf97df6f313df5b3798172504))

For a successful upgrade of Sentilo **from release 1.8.0** you must take the following steps before you actually begin the build and deploy process of the new release. 

### Step 1: stop Sentilo
Completely stop your Sentilo platform (stop agents, PubSub server and Tomcat server) 

### Step 2: take a backup from your backend
It is not mandatory, but it's best practice to ensure you have a backup of MongoDB & Redis in the event something goes wrong.


## Migrating from 1.7 to 1.8
As in previous versions, Sentilo release 1.8 adds some new features as well as fixes some minor bugs from previous releases ([changelog](https://github.com/sentilo/sentilo/commit/a67bf99400b008541c40ff5715db49b65f65d22f))

For a successful upgrade of Sentilo **from release 1.7.0** you must take the following steps before you actually begin the build and deploy process of the new release. 

### Step 1: stop Sentilo
Completely stop your Sentilo platform (stop agents, PubSub server and Tomcat server) 

### Step 2: take a backup from your backend
It is not mandatory, but it's best practice to ensure you have a backup of MongoDB & Redis in the event something goes wrong.

### Step 3: run MongoDB migration script
Among the changes made in this release, there is a set of features that involves an upgrade of the data stored in MongoDB.

Once downloaded the new release, you can find the MongoDB upgrade script in your local directory: 

    /%sentilo_local_path%/scripts/upgrades/1.8.0/mongodb/upgrade_1.8.0.js

where %sentilo_local_path% is the directory where you have downloaded and save the Sentilo code.

To execute it you only need to run the following command from your command line:

    mongo –u sentilo –p sentilo sentilo  /%sentilo_local_path%/scripts/upgrades/1.8.0/mongodb/upgrade_1.8.0.js

Please keep in mind that the default Sentilo MongoDB settings, as defined in the  [Setup](http://www.sentilo.io/xwiki/bin/view/Sentilo.Community.Documentation/Setup#HMongoDBsettings) page, has been used to run the previous command. If you have modified these settings, be sure to make the appropriate changes to above command before running it.


## Migrating from 1.6 to 1.7
As in previous versions, Sentilo release 1.7 adds some new features as well as fixes some minor bugs from previous releases ([changelog](https://github.com/sentilo/sentilo/commit/fe185ff3545a243998d6fdfd686e9acdb72e33a3))

For a successful upgrade of Sentilo **from release 1.6.0** you must take the following steps before you actually begin the build and deploy process of the new release. 

### Step 1: stop Sentilo
Completely stop your Sentilo platform (stop agents, PubSub server and Tomcat server) 

### Step 2: take a backup from your backend
It is not mandatory, but it's best practice to ensure you have a backup of MongoDB & Redis in the event something goes wrong.

### Step 3: run MongoDB migration script
Among the changes made in this release, there is a set of features that involves an upgrade of the data stored in MongoDB.

Once downloaded the new release, you can find the MongoDB upgrade script in your local directory: 

    /%sentilo_local_path%/scripts/upgrades/1.7.0/mongodb/upgrade_1.7.0.js

where %sentilo_local_path% is the directory where you have downloaded and save the Sentilo code.

To execute it you only need to run the following command from your command line:

    mongo –u sentilo –p sentilo sentilo  /%sentilo_local_path%/scripts/upgrades/1.7.0/mongodb/upgrade_1.7.0.js

Please keep in mind that the default Sentilo MongoDB settings, as defined in the  [Setup](http://www.sentilo.io/xwiki/bin/view/Sentilo.Community.Documentation/Setup#HMongoDBsettings) page, has been used to run the previous command. If you have modified these settings, be sure to make the appropriate changes to above command before running it.

## Migrating from 1.5 to 1.6
As in previous versions, Sentilo release 1.6 adds some new features as well as fixes some minor bugs from previous releases ([changelog](https://github.com/sentilo/sentilo/commit/465af7dda2e9827a4971a334c6d66ea6357144eb))

For a successful upgrade of Sentilo **from release 1.5.0** you must take the following steps before you actually begin the build and deploy process of the new release. 

### Step 1: stop Sentilo
Completely stop your Sentilo platform (stop agents, PubSub server and Tomcat server) 

### Step 2: take a backup from your backend
It is not mandatory, but it's best practice to ensure you have a backup of MongoDB & Redis in the event something goes wrong.

### Step 3: run backend migration scripts
Among the changes made in this release, there is a set of features that involves an upgrade of the data stored in MongoDB, Redis and Relational server, either due to the resolution of a bug or because it has changed the internal structure of a document.

Once downloaded the new release, you can find the migration scripts in your local directory: 

    /%sentilo_local_path%/scripts/upgrades/1.6.0/

where %sentilo_local_path% is the directory where you have downloaded and save the Sentilo code.

#### Upgrade MongoDB
Changes in MongoDB are classified into two main categories: 
* Remove wrong role USER from _admin _user
* Put default values for both sensor state and alert active fields. By default, all sensors and alerts are set as active. 

The upgrade script is located at:

    /%sentilo_local_path%/scripts/upgrades/1.6.0/mongodb/upgrade_1.6.0.js

To execute it you only need to run the following command from your command line:

    mongo –u sentilo –p sentilo sentilo  /%sentilo_local_path%/scripts/upgrades/1.6.0/mongodb/upgrade_1.6.0.js

Please keep in mind that the default Sentilo MongoDB settings, as defined in the  [Setup](http://www.sentilo.io/xwiki/bin/view/Sentilo.Community.Documentation/Setup#HMongoDBsettings) page, has been used to run the previous command. If you have modified these settings, be sure to make the appropriate changes to above command before running it.


#### Upgrade Redis
Changes in Redis are classified into two categories too:
* Rename some internals keys
* Initialize retry parameters values  in existing subscriptions

To apply these changes three [Lua](http://www.lua.org/) scripts are provided, located at:

    /%sentilo_local_path%/scripts/upgrades/1.6.0/redis/

To execute these scripts you only need to run the following commands from your command line (in that order):

    redis-cli  -a sentilo --eval  /%sentilo_local_path%/scripts/upgrades/1.6.0/redis/rename_alert_keys.lua
    redis-cli  -a sentilo --eval  /%sentilo_local_path%/scripts/upgrades/1.6.0/redis/change_alerts.lua
    redis-cli  -a sentilo --eval  /%sentilo_local_path%/scripts/upgrades/1.6.0/redis/change_subscriptions.lua

As pointed out above, the default Sentilo Redis settings, as defined in the [Setup]( http://www.sentilo.io/xwiki/bin/view/Sentilo.Community.Documentation/Setup#HRedissettings) page, has been used to run these commands. If you have modified these settings be sure to make the appropriate changes to each previous command before running them.

#### Upgrade relational tables
_**If you have not installed the relational agent, you can skip this step.**_

We have added two new columns to all Sentilo tables, named _publisher _and _event_timestamp_, aimed to identify who has published an event and when this event has been published at Sentilo. 

To upgrade your Sentilo tables, you should execute the appropriate commands that you could find at the folder:

    /%sentilo_local_path%/Sentilo-agent-relational/src/main/resources/bd

Into this folder you will find scripts to execute the update for MySQL (_upgrade_script_mysql_160.sql_) and for Oracle (_upgrade_script_oracle_160.sql_).  


## Migrating from 1.4 to 1.5
Sentilo release 1.5 adds some new features as well as fixes some minor bugs from previous releases ([changelog] (https://github.com/sentilo/sentilo/commit/af5a2bfa200e046a3716d502fe8d29ccbd548d12))

For a successful upgrade of Sentilo **from release 1.4.0** you must take the following steps before you actually begin the build and deploy process of the new release.

### Step 1: stop Sentilo
Stop your Sentilo platform

### Step 2: take a backup from your backend
It is not mandatory, but it's best practice to ensure you have a backup of MongoDB & Redis in the event something goes wrong.

### Step 3: run backend migration scripts
Among the changes made in this release, there is a set of features that involves an upgrade of the data stored in MongoDB, Redis and MySQL, either due to the resolution of a bug or because it has changed the internal structure of a document.

Starting with this release, we provide a set of migration scripts aimed to simplify this upgrade process. You can find these scripts in your local directory: 

    /%sentilo_local_path%/scripts/upgrades/1.5.0/

where `%sentilo_local_path%` is your local Sentilo installation path.

#### Upgrade MongoDB
Changes in MongoDB are classified into two main categories: 
* insert new data related to the multi-tenant feature (such as the default super admin user and the default tenant) 
* and for each stored document, rename of an audit field. 

The upgrade script is located at:
  
    /%sentilo_local_path%/scripts/upgrades/1.5.0/mongodb/upgrade_1.5.0.js

But take note that **you should review it** before running it. In particular, you should review/modify the default super admin credentials and e-mail:

    db.user.insert({ "_id" : "sadmin", "_class" : "org.sentilo.web.catalog.domain.User", "password" : "change_it",  
    "passwordRepeat" : "change_it", "name" : "SuperAdmin user", "description" : "SuperAdmin user.", "email" : 
    "fill_in@your.mail", "createdAt" : new ISODate(), "active" : true, "roles" : [  "SUPER_ADMIN" ] }); 


Once you have change the default data, to execute the upgrade script you only need to run the following command from your Sentilo server:

    mongo –u sentilo –p sentilo sentilo /%sentilo_local_path%/scripts/upgrades/1.5.0/mongodb/upgrade_1.5.0.js

Please keep in mind that the default Sentilo MongoDB settings, as defined in the [Setup](http://www.sentilo.io/xwiki/bin/view/Sentilo.Community.Documentation/Setup#HMongoDBsettings) page, has been used to run the previous command. If you have modified these settings, be sure to make the appropriate changes to above command before running it.

#### Upgrade Redis
Changes in Redis are classified into two categories too:
* Rename some internals keys
* Create new pairs (key,value) to initialize the new metrics used internally by Sentilo.

To apply these changes two [Lua](http://www.lua.org/) scripts are provided, located at:

    /%sentilo_local_path%/scripts/upgrades/1.5.0/redis/

To execute these scripts you only need to run the following commands from your Sentilo server:

    redis-cli  -a sentilo --eval  /%sentilo_local_path%/scripts/upgrades/1.5.0/redis/init_metric_keys.lua
    redis-cli  -a sentilo --eval  /%sentilo_local_path%/scripts/upgrades/1.5.0/redis/rename_alert_keys.lua

As pointed out above, the default Sentilo Redis settings, as defined in the [Setup]( http://www.sentilo.io/xwiki/bin/view/Sentilo.Community.Documentation/Setup#HRedissettings) page, has been used to run these commands. If you have modified these settings be sure to make the appropriate changes to each previous command before running them.

#### Upgrade relational tables
_**If you have not installed the relational agent, you can skip this step.**_

We have added a new TIMESTAMP column to all Sentilo tables, named `published_at`, aimed to simplify and speed up  your SQL searches by timestamp. 

To upgrade your Sentilo tables, you should execute the appropriate commands that you could find at the folder:

    /%sentilo_local_path%/Sentilo-agent-relational/src/main/resources/bd/

Into this folder you will find scripts to execute the update for MySQL (_upgrade_script_mysql_150.sql_) and for Oracle (_upgrade_script_oracle_150.sql_).  

For example, for MySQL you should execute:

    -- For MySQL
    ALTER TABLE sentilo_observations ADD published_at TIMESTAMP NULL;
    ALTER TABLE sentilo_orders ADD published_at TIMESTAMP NULL;
    ALTER TABLE sentilo_alarms ADD published_at TIMESTAMP NULL;

    update sentilo_observations set published_at = STR_TO_DATE(timestamp, '%d/%m/%Y"T"%H:%i:%s') where published_at  is null;
    update sentilo_alarms set published_at = STR_TO_DATE(timestamp, '%d/%m/%Y"T"%H:%i:%s') where published_at is null;
    update sentilo_orders set published_at = STR_TO_DATE(timestamp, '%d/%m/%Y"T"%H:%i:%s') where published_at is null;
    commit;

### Step 4: Configure new features and start Sentilo
Now that you have upgraded to 1.5 version, and if you are interested in such features, you should be able to configure the new features provided with this version: multi-tenant instance and anonymous access to Sentilo API.

You could read on the [Setup](http://www.sentilo.io/xwiki/bin/view/Sentilo.Community.Documentation/Setup) page about how to configure Sentilo to enable these features. 

## Migrating from 1.3 to 1.4
For a successful upgrade of Sentilo from release 1.3.0 take the following steps before you start the download, build and deploy process of the new release.

### Backup MongoDB database
It is not mandatory, but it's best practice to ensure you have a backup in the event something goes wrong.

### Set the timezone in your Tomcat server to UTC
To set Timezone in Tomcat, the startup script (e.g. `catalina.sh` or `setup.sh`) must be modified to include the following code:

`-Duser.timezone=UTC`

### Upgrade component icon value in database
As you might have read (issue [#25](https://github.com/sentilo/sentilo/issues/25)), this release has improved the icons types and load. You have two options for upgrade the older icons:
* Modify them via the administrative console (Component Type CRUD.
* Modify them directly on MongoDB

The last option implies that you must run the following command in your MongoDB database:

    db.componentType.find({"_class" : "org.sentilo.web.catalog.domain.ComponentType"}).forEach(function (e) { 
        if(e.icon){ 
            db.componentType.update({"_id" : e._id}, {$set:{icon:"pins"+e.icon}});
        }
    });

To do it, you could copy the previous code into a new javascript file (*.js) in your file system, and from the command line run the following command:

    mongo yourFile.js


### Modify location field definition in MongoDB
As you might have read (issue [#11](https://github.com/sentilo/sentilo/issues/11)), Sentilo now allows register components with more than one coordinate. This means that current location field definition must be upgrade on MongoDB.

To do it, we proceed as in the previous case: copy into a new javascript file the following commands:

    db.component.update({"_class" : "org.sentilo.web.catalog.domain.Component"},{ $rename: { 'location': 'locationOld' } }, { multi: true } );

    db.component.find({"_class" : "org.sentilo.web.catalog.domain.Component"}).forEach(function (e) { 
     if(e.locationOld){ 
      db.component.update({"_id" : e._id}, { $push: { "location.centroid" : {$each : [parseFloat(e.locationOld.longitude), parseFloat(e.locationOld.latitude)] }}} );
      db.component.update({"_id" : e._id}, { $push: { "location.coordinates" : {$each : [{longitude:parseFloat(e.locationOld.longitude), latitude:parseFloat(e.locationOld.latitude)}] }}} );
     }
    });
    
    db.component.update({"_class":"org.sentilo.web.catalog.domain.Component"},{ $unset: {locationOld: ""}},{ multi: true });

and run from command line: 

    mongo yourFile.js

## Migrating from 1.2 to 1.3
The release 1.3 have two changes that may not be compatible with an older release of Sentilo. 

### Add new column to sentilo_observations table
If you have deployed the relational agent, to upgrade to release 1.3 you must first update your relational schema where observations are persisted. This is because a new field (`location`) has been added to the list of attributes that are persisted by the agent.

All you need to do is to run the following command in your relational schema to do this update:

   `ALTER TABLE sentilo_observations ADD location varchar(50);`

### Add new ADMIN role
`ADMIN `is a new role that lets you control who can modify a catalog resource (`sensors` and `components`) via the API REST. By default, the only entities that can modify a resource are the _resource owner_ and the _sentilo-catalog_ (these two entities must always be able to do this).

In older releases of Sentilo, a resource could be modified by any entity with the `WRITE` permission over their owner. But now is mandatory to have the `ADMIN` permission.

Run the following commands in your MongoDB database to update your old permissions and assign the `ADMIN` role to
* any entity over itself 
* and the `sentilo-catalog` over any entity

  `db.permission.update({ $where: "this.source == this.target" } , { $set: {type:"ADMIN"} }, { multi: true });`

  `db.permission.update({ source: "sentilo-catalog" } , { $set: {type:"ADMIN"} }, { multi: true }); `


## Migrating from 1.1 to 1.2
The main change in release 1.2 is to set UTC as the default platform's timezone: all internal timestamps are interpreted and persisted as UTC.  And all input timestamps are also interpreted as UTC (if not timezone indicated when timestamp is sent via the API).

If you want to work with a different timezone, you must follow the following steps:

* Use the format `dd/MM/yyyy'T'HH:mm:ssZ` to send timestamps to the platform via the API, where Z is a [RFC 822 timezone](http://docs.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html#rfc822timezone) 

* Set the new catalog property `catalog.default.timezone` to your local timezone for convert timestamps before show it in graphics. For example, `catalog.default.timezone=CET` will convert all internal timestamps, based on UTC, to CET before show them in the graphics.  

## Migrating from 1.0 to 1.1
All changes in release 1.1 are compatible with release 1.0, so to do the upgrade is only necessary to download, build and deploy the platform.



