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
