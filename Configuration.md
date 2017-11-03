# Configuration
## web.xml
`web.xml` contains several important configurations, most notable the following:

|Tag|Description|
|---|---|
|`<servlet-name>`|The name that appears in the URL|
|`<url-pattern>`|Defines what file ending (in the URL) will be used to start the servlet. Should be `*.jsf`(default) or `*.xhtml`|
|`<context-param>`|`javax.faces.WEBAPP_RESOURCES_DIRECTORY` defines where the resources will be fetched from. Should be `/resources`|
|`<welcome-fall>`|Defines which file(s) should be looked for on path `/`|

## config.properties
`config.properties` defines application properties that are read at startup. If a value is not defined in the file, the default value defined in `EnumConfig`is used. 

For completeness sake, the available options are listed below. The most up-to-date values can be found in `EnumConfig`.

|Key|Default Value|Description|
|---|---|---|
|PBKDF2_COST|16|The cost the password hashing function should use. Higher is better, but you should make sure your hardware and users can handle the load/waiting time.|