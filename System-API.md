### /_system
The _system resource returns a JSON object containing the system information for the running server.

#### /_system/properties
Display all system properties available within the JVM.

###### Request
```
GET /_system/properties
Accept: application/json
Host: localhost:8080
```

###### Response
``` json
HTTP/1.1 200 OK
Content-Encoding: gzip
Content-Type: application/json
Date: Tue, 24 Feb 2015 08:16:17 GMT
Server: Apache-Coyote/1.1
Transfer-Encoding: chunked
Vary: Accept-Encoding

{
    "awt.toolkit": "sun.lwawt.macosx.LWCToolkit", 
    "file.encoding": "UTF-8", 
    "file.encoding.pkg": "sun.io", 
    "file.separator": "/", 
    "ftp.nonProxyHosts": "local|*.local|169.254/16|*.169.254/16", 
    ...
}
```

#### /_system/versions
Display all the versions of the deployed components.

###### Request
```
GET /_system/versions
Accept: application/json
Host: localhost:8080
```

###### Response
``` json
HTTP/1.1 200 OK
Content-Encoding: gzip
Content-Type: application/json
Date: Tue, 24 Feb 2015 08:16:17 GMT
Server: Apache-Coyote/1.1
Transfer-Encoding: chunked
Vary: Accept-Encoding

{
    "Hippo Release Version": "7.9.5", 
    "Project Version": "1.01.00-SNAPSHOT"
}

```

#### /_system/hardware
Display all the hardware specs of the machine.

###### Request
```
GET /_system/hardware
Accept: application/json
Host: localhost:8080
```

###### Response
``` json
HTTP/1.1 200 OK
Content-Encoding: gzip
Content-Type: application/json
Date: Tue, 24 Feb 2015 08:16:17 GMT
Server: Apache-Coyote/1.1
Transfer-Encoding: chunked
Vary: Accept-Encoding

{
    "OS architecture": "x86_64", 
    "OS name": "Mac OS X", 
    "OS version": "10.10.2", 
    "Processors": "# 8"
}

```

#### /_system/jvm
Display all the JVM information.

###### Request
```
GET /_system/jvm
Accept: application/json
Host: localhost:8080
```

###### Response
``` json
HTTP/1.1 200 OK
Content-Encoding: gzip
Content-Type: application/json
Date: Tue, 24 Feb 2015 08:16:17 GMT
Server: Apache-Coyote/1.1
Transfer-Encoding: chunked
Vary: Accept-Encoding

{
    "Java VM": "Java HotSpot(TM) 64-Bit Server VM", 
    "Java vendor": "Oracle Corporation", 
    "Java version": "1.7.0_71", 
    "Memory free": "139.45 MB", 
    "Memory in use": "207.05 MB", 
    "Memory maximum": "455 MB", 
    "Memory taken": "346.5 MB", 
    "Memory total free": "247.95 MB"
}
```