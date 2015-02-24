### /nodes
The nodes resource returns a JSON object containing the JCR node information.

#### **GET** `/nodes{path:.*}`
Returns a JCR node at the given path.

###### Path parameters

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>path</th>
        <td>true</td>
        <td>Path of the node to retrieve</td>
        <td>string</td>
    </tr>
</table>

###### Query parameters

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>depth</th>
        <td>false</td>
        <td>Depth of the retrieval</td>
        <td>int</td>
    </tr>
</table>


###### Request
```
GET /nodes/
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
    "identifier": "cafebabe-cafe-babe-cafe-babecafebabe", 
    "mixinTypes": [
        "mix:referenceable"
    ], 
    "name": "", 
    "nodes": [], 
    "path": "/", 
    "primaryType": "rep:root", 
    "properties": []
}
```

#### **POST** `/nodes{path:.*}`
Adds a node and it's properties as a child of the provided location

###### Path parameters

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>path</th>
        <td>true</td>
        <td>Path of the node to which to add the new node e.g. &#39;/content/documents/&#39;</td>
        <td>string</td>
    </tr>
</table>

###### Request body

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>body</th>
        <td>false</td>
        <td></td>
        <td><a href="#node">node</a></td>
    </tr>
</table>

###### Request
```
POST /nodes/
Accept: application/json
Host: localhost:8080
```
##### Request payload
``` json
{
  "name": "test",
  "primaryType": "nt:unstructured"
}
```

###### Response
```
Status Code:201 Created
Access-Control-Allow-Credentials:false
Access-Control-Allow-Origin:*
Content-Length:0
Date:Tue, 24 Feb 2015 10:26:53 GMT
Location:http://localhost:8080/cms/rest/api/nodes/test
```

#### **PUT** `/nodes{path:.*}`
Updates a node and it's properties. To update a node you need to provide the entire entity. The entity will be replaced with the  provided data. Be careful in case you want to update entire node structures, because the UUIDs will be  regenerated.

###### Path parameters

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>path</th>
        <td>true</td>
        <td>Path of the node to which to update e.g. &#39;/content/documents/test&#39;</td>
        <td>string</td>
    </tr>
</table>

###### Request body

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>body</th>
        <td>false</td>
        <td></td>
        <td><a href="#node">node</a></td>
    </tr>
</table>

###### Request
```
PUT /nodes/test
Accept: application/json
Host: localhost:8080
```
##### Request payload
``` json
{
  "name": "test",
  "primaryType": "nt:unstructured"
}
```

###### Response
```
Status Code:204 No Content
Access-Control-Allow-Credentials:false
Access-Control-Allow-Origin:*
Content-Length:0
Date:Tue, 24 Feb 2015 10:26:53 GMT
```

#### **DELETE** `/nodes{path:.*}`
Deletes a node (and child-nodes)

###### Path parameters

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>path</th>
        <td>true</td>
        <td>Path of the node to delete e.g. &#39;/content/documents/&#39;</td>
        <td>string</td>
    </tr>
</table>

###### Response
```
Status Code:204 No Content
Access-Control-Allow-Credentials:false
Access-Control-Allow-Origin:*
Content-Length:0
Date:Tue, 24 Feb 2015 10:26:53 GMT
```


## <a name="node">node</a>

<table border="1">
    <tr>
        <th>type</th>
        <th>required</th>
        <th>access</th>
        <th>description</th>
        <th>notes</th>
    </tr>
    <tr>
        <td>Array[string]</td>
        <td>optional</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
    </tr>
    <tr>
        <td><a href="#node">Array[node]</a></td>
        <td>optional</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
    </tr>
    <tr>
        <td>string</td>
        <td>required</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
    </tr>
    <tr>
        <td><a href="#property">Array[property]</a></td>
        <td>optional</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
    </tr>
    <tr>
        <td>string</td>
        <td>optional</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
    </tr>
    <tr>
        <td>string</td>
        <td>required</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
    </tr>
    <tr>
        <td>string</td>
        <td>optional</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
    </tr>
</table>