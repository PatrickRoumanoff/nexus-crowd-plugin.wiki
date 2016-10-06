# Welcome to Nexus-crowd-plugin.
This fork is to keep an up to date version of the nexus-crowd-plugin. With so many updates both on the nexus and crowd front, it's hard to keep track! And those two awesome products work so well together....

## Usage for Nexus 3.0.x+
1. Add a `nexus` application to Crowd with a `SECRET` secret

1. Create a file called `crowd-plugin.properties` under `NEXUS_HOME/etc`
    ```
applicationName=nexus
applicationPassword=SECRET
crowdServerUrl=http://host:port/crowd/
    ```
    You can also use the following properties
    * cacheTTL (value is seconds; default value is 3600 seconds)
    * httpMaxConnections (default value is 20)
    * httpTimeout (value in milliseconds; default value is 5000msecs)
    * httpProxyHost
    * httpProxyPort
    * httpProxyUsername
    * httpProxyPassword

1. Copy the bundle under `NEXUS_HOME/deploy` (we don't know yet if this is the best way to deploy in production in Karaf

1. Start Nexus and use the Administration->Security->Realms page to add `OSS Crowd Authentication Realm` to the list of active realms (at the botton so you can still use the admin account stored in Nexus DB for which you have changed the password, right ?).

---
## Usage for Nexus < 3.0
1. Add a `nexus` application to Crowd with a `SECRET` secret

1. Create a file called `crowd-plugin.xml` under `sonatype-work/nexus/conf`
    ```
<?xml version="1.0" encoding="UTF-8"?>
<crowdConfiguration>
  <crowdServerUrl>http://host:port/crowd/</crowdServerUrl>
  <applicationName>nexus</applicationName>
  <applicationPassword>SECRET</applicationPassword>
</crowdConfiguration>
    ```

1. unzip the bundle under `sonatype-work/nexus/plugin-repository`

1. Start Nexus and use the Administration->Server panel to add `OSS Crowd Authentication Realm` to the list of active realms.


## Plugin Download
* For nexus 2.7.x: [nexus-crowd-plugin-2.7.0-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-2.7.0-bundle.zip)
* For nexus before 2.7.x: [nexus-crowd-plugin-2.0.7-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-2.0.7-bundle.zip)
* For nexus 2.8.x: [nexus-crowd-plugin-2.8.1-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-2.8.1-bundle.zip)
* For nexus 2.9.x: [nexus-crowd-plugin-2.9.0-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-2.9.0-bundle.zip)
* For nexus 3.0.x: [nexus-crowd-plugin-3.0.0.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-3.0.0.jar)

Watch out for the confusing version numbers, version 2.7.0 is for nexus 2.7 and version 2.0.7 is for nexus before 2.7.

## Plan for next iterations
* use a properties file (instead of XML)
* enable a group filter
* provide a configuration UI
* enable Single Sign On (SSO)

## Authors and Contributors
@PatrickRoumanoff and @flopma based on initial work by @justinedelson from @sonatype
