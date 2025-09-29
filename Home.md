# Welcome to Nexus-crowd-plugin.
This fork is to keep an up to date version of the nexus-crowd-plugin. With so many updates both on the nexus and crowd front, it's hard to keep track! And those two awesome products work so well together....

## Setup
### Usage for Nexus 3.x
#### Prerequisite: Maven must be installed on the system in order to proceed (useful for Docker containers)

1. Add a `nexus` application to Crowd with a `SECRET` secret

1. Look into the file `bin/nexus.vmoptions` to locate the value of parameter `karaf.etc`

1. Create a file called `crowd-plugin.properties` under `<karaf.etc>` folder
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

1. if deploying on Nexus under 3.81.x

    1. Copy the bundle under `NEXUS_HOME/system/com/roumanoff/nexus/nexus-crowd-plugin/<version>/nexus-crowd-plugin-<version>.jar`  
    1. Modify the file `<karaf.etc>/startup.properties`, add the new line `mvn\:com.roumanoff.nexus/nexus-crowd-plugin/<version> = 200`

1. if deploying on Nexus >= 3.81.x

    1. Inject the JAR `nexus-crowd-plugin-<version>.jar` into the Nexus Repository JAR found in the `/bin/` folder.  
Store the plugin JAR inside the Nexus JAR at location `/BOOT-INF/lib/`

1. Start Nexus and use the Administration->Security->Realms page to add `OSS Crowd Authentication Realm` to the list of active realms (at the bottom so you can still use the admin account stored in Nexus DB for which you have changed the password, right ?).


### Usage for Nexus < 3.0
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
* For nexus 3.84.x: [nexus-crowd-plugin-3.84.1.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-3.84.1/nexus-crowd-plugin-3.84.1.jar)
* For nexus 3.81.x: [nexus-crowd-plugin-3.81.1.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-3.81.1/nexus-crowd-plugin-3.81.1.jar)
* For nexus 3.56.x: [nexus-crowd-plugin-3.56.0.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-3.56.0/nexus-crowd-plugin-3.56.0.jar)
* For nexus 3.52.x: [nexus-crowd-plugin-3.52.0.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-3.52.0/nexus-crowd-plugin-3.52.0.jar)
* For nexus 3.48.x: [nexus-crowd-plugin-3.48.0.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-3.48.0/nexus-crowd-plugin-3.48.0.jar)
* For nexus 3.38.x: [nexus-crowd-plugin-3.38.1.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-3.38.1/nexus-crowd-plugin-3.38.1.jar)
* For nexus 3.34.x: [nexus-crowd-plugin-3.34.1.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-3.34.1/nexus-crowd-plugin-3.34.1.jar)
* For nexus 3.31.x: [nexus-crowd-plugin-3.31.0.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/3.31.0/nexus-crowd-plugin-3.31.0.jar)
* For nexus 3.6.x: [nexus-crowd-plugin-3.6.2.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-3.6.2/nexus-crowd-plugin-3.6.2.jar)
* For nexus 3.3.x: [nexus-crowd-plugin-3.3.1.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-3.3.1.jar)
* For nexus 3.1.x: [nexus-crowd-plugin-3.1.0.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-3.1.0.jar)
* For nexus 3.0.x: [nexus-crowd-plugin-3.0.0.jar](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-3.0.0.jar)

* For nexus 2.14.x: [nexus-crowd-plugin-2.14.0-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/releases/download/nexus-crowd-plugin-2.14.0/nexus-crowd-plugin-2.14.0-bundle.zip)
* For nexus 2.9.x: [nexus-crowd-plugin-2.9.0-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-2.9.0-bundle.zip)
* For nexus 2.8.x: [nexus-crowd-plugin-2.8.1-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-2.8.1-bundle.zip)
* For nexus 2.7.x: [nexus-crowd-plugin-2.7.0-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-2.7.0-bundle.zip)
* For nexus before 2.7.x: [nexus-crowd-plugin-2.0.7-bundle.zip](https://github.com/PatrickRoumanoff/nexus-crowd-plugin/wiki/nexus-crowd-plugin-2.0.7-bundle.zip)

Watch out for the confusing version numbers, version 2.7.0 is for nexus 2.7 and version 2.0.7 is for nexus before 2.7.

## Plan for next iterations
* enable a group filter
* provide a configuration UI
* enable Single Sign On (SSO)

## Authors and Contributors
@PatrickRoumanoff and @flopma based on initial work by @justinedelson from @sonatype
