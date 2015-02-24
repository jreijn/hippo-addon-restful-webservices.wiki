### /_query
The _query resource returns a JSON object containing JCR query results returned from the server.

#### GET /_query
Returns JCR query based results

###### Query parameters

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>statement</th>
        <td>true</td>
        <td>JCR valid query syntax. &#39;//element(*,hippo:document) order by @jcr:score descending&#39;</td>
        <td>string</td>
    </tr>
    <tr>
        <th>language</th>
        <td>true</td>
        <td>JCR query language e.g &#39;xpath, sql&#39; or &#39;JCR-SQL2&#39;</td>
        <td>string</td>
    </tr>
    <tr>
        <th>limit</th>
        <td>false</td>
        <td>Sets the maximum size of the result set.</td>
        <td>int</td>
    </tr>
    <tr>
        <th>offset</th>
        <td>false</td>
        <td>Sets the start offset of the result set.</td>
        <td>int</td>
    </tr>
</table>


###### Request
```
GET /_query/?statement=//element(*,hippo:document) order by @jcr:score descending&language=xpath&limit=200
Accept: application/json
Host: localhost:8080
```

###### Response
``` json
HTTP/1.1 200 OK
Content-Encoding: gzip
Content-Type: application/json
Date: Mon, 23 Feb 2015 08:16:17 GMT
Server: Apache-Coyote/1.1
Transfer-Encoding: chunked
Vary: Accept-Encoding

{
  "nodes": [
    {
      "score": 0.0947888195514679,
      "link": "http://localhost:8080/cms/rest/api/nodes/hippo:configuration/hippo:queries/hippo:templates/new-folder/hippostd:templates/hippostd:folder",
      "fields": {
        "jcr:primaryType": "hippostd:folder",
        "jcr:path": "/hippo:configuration/hippo:queries/hippo:templates/new-folder/hippostd:templates/hippostd:folder",
        "jcr:score": "95"
      }
    },
    {
      "score": 0.0947888195514679,
      "link": "http://localhost:8080/cms/rest/api/nodes/hippo:configuration/hippo:queries/hippo:templates/new-collection/hippostd:templates/hippostd:folder",
      "fields": {
        "jcr:primaryType": "hippostd:folder",
        "jcr:path": "/hippo:configuration/hippo:queries/hippo:templates/new-collection/hippostd:templates/hippostd:folder",
        "jcr:score": "95"
      }
    }
  ],
  "hits": 81,
  "took": 3
}
```

#### **POST** `/_query/`

Query for specific JCR nodes. This method is especially useful when the query exceeds the maximum length of the URL.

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
        <td><a href="#search">search</a></td>
    </tr>
</table>

###### Request body

``` json
{
  "statement":"/jcr:root/content/documents//element(*,hippo:document)",
  "language":"xpath",
  "limit":5
}
```

###### Response
``` json
HTTP/1.1 200 OK
Content-Encoding: gzip
Content-Type: application/json
Date: Mon, 23 Feb 2015 08:16:17 GMT
Server: Apache-Coyote/1.1
Transfer-Encoding: chunked
Vary: Accept-Encoding

{
  "nodes": [
    {
      "score": 0.0947888195514679,
      "link": "http://localhost:8080/cms/rest/api/nodes/hippo:configuration/hippo:queries/hippo:templates/new-folder/hippostd:templates/hippostd:folder",
      "fields": {
        "jcr:primaryType": "hippostd:folder",
        "jcr:path": "/hippo:configuration/hippo:queries/hippo:templates/new-folder/hippostd:templates/hippostd:folder",
        "jcr:score": "95"
      }
    },
    {
      "score": 0.0947888195514679,
      "link": "http://localhost:8080/cms/rest/api/nodes/hippo:configuration/hippo:queries/hippo:templates/new-collection/hippostd:templates/hippostd:folder",
      "fields": {
        "jcr:primaryType": "hippostd:folder",
        "jcr:path": "/hippo:configuration/hippo:queries/hippo:templates/new-collection/hippostd:templates/hippostd:folder",
        "jcr:score": "95"
      }
    }
  ],
  "hits": 81,
  "took": 3
}
```

## <a name="search">search</a>

<table border="1">
    <tr>
        <th>type</th>
        <th>required</th>
        <th>access</th>
        <th>description</th>
        <th>notes</th>
    </tr>
    <tr>
        <td>int</td>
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
        <td>int</td>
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
</table>