# Upgrade Sentilo

This page describe how to upgrade Sentilo to the new releases.

## Migrating from 1.2 to 1.3

TODO

## Migrating from 1.1 to 1.2
The main change in release 1.2 is to set UTC as the default platform's timezone: all internal timestamps are interpreted and persisted as UTC timestamps.  And all input timestamps are also interpreted as UTC timestamps (if not timezone indicated when timestamp is sent via the API).

If you want to work with a different timezone, you must follow the following steps:

* Use the format `dd/MM/yyyy'T'HH:mm:ssZ` to send timestamps to the platform via the API, where Z is a [RFC 822 timezone](http://docs.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html#rfc822timezone) 

* Set the new catalog property `catalog.default.timezone` to your local timezone for convert timestamps before show it in graphics. For example, `catalog.default.timezone=CET` will convert all internal UTC timestamps to CET before show them in the graphics.  

## Migrating from 1.0 to 1.1
All changes in release 1.1 are compatible with release 1.0, so to do the upgrade is only necessary to download, build and deploy the platform.



