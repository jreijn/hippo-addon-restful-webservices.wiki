### /_stats
The _stats resource returns a JSON object containing the statistics for the running server.

#### /_stats/repository
Display all statistics about the repository instance; nr of sessions, queries, bundle operations

###### Request
```
GET /_stats/repository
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

[
    {
        "key": "BUNDLE_CACHE_ACCESS_COUNTER", 
        "value": {
            "counter": 0, 
            "valuePerHour": [
                0, 
                ..,
                0, 
                0
            ], 
            "valuePerMinute": [
                0, 
                ..,
                0, 
                284734
            ], 
            "valuePerSecond": [
                14478, 
                7874, 
                ..,
                0, 
                0
            ], 
            "valuePerWeek": [
                0, 
                ..,
                0, 
                0
            ]
        }
    }, ..
]
```

The statistics are divided into several topics and all have their own key. The keys available in the statistics API are:

### Available statistics keys

#### Bundle Cache statistics

* BUNDLE_CACHE_ACCESS_COUNTER
* BUNDLE_CACHE_MISS_AVERAGE
* BUNDLE_CACHE_MISS_COUNTER
* BUNDLE_CACHE_MISS_DURATION
* BUNDLE_CACHE_SIZE_COUNTER

#### Bundle statistics

* BUNDLE_READ_COUNTER
* BUNDLE_WRITE_AVERAGE
* BUNDLE_WRITE_COUNTER
* BUNDLE_WRITE_DURATION

#### Query statistics

* QUERY_AVERAGE
* QUERY_COUNT
* QUERY_DURATION

#### Session statistics

* SESSION_COUNT
* SESSION_LOGIN_COUNTER
* SESSION_READ_AVERAGE
* SESSION_READ_COUNTER
* SESSION_READ_DURATION
* SESSION_WRITE_AVERAGE
* SESSION_WRITE_COUNTER
* SESSION_WRITE_DURATION

- - -
#### **GET** `/_stats/repository/type/{key}`
Display specific statistics based on the statistics key. See the available statistics keys.


###### Query parameters

<table border="1">
    <tr>
        <th>Parameter</th>
        <th>Required</th>
        <th>Description</th>
        <th>Data Type</th>
    </tr>
    <tr>
        <th>key</th>
        <td>true</td>
        <td>The key of the statistics to fetch (e.g. BUNDLE_READ_COUNTER)</td>
        <td>string</td>
    </tr>
</table>

###### Example request
```
GET /_stats/repository/type/BUNDLE_CACHE_ACCESS_COUNTER
Accept: application/json
Host: localhost:8080
```

###### Example response
``` json
[
    {
        "key": "BUNDLE_CACHE_ACCESS_COUNTER", 
        "value": {
            "counter": 0, 
            "valuePerHour": [
                0, 
                ..,
                0, 
                0
            ], 
            "valuePerMinute": [
                0, 
                ..,
                0, 
                284734
            ], 
            "valuePerSecond": [
                14478, 
                7874, 
                ..,
                0, 
                0
            ], 
            "valuePerWeek": [
                0, 
                ..,
                0, 
                0
            ]
        }
    }
]
```

- - -
#### **GET** `/_stats/queries/popular`

Displays the most popular queries. To see these statistics the Query statistic collection needs to be enabled.
This can be done by setting the **-Dorg.apache.jackrabbit.api.stats.ALL=true** system parameter.

###### Example request
```
GET /_stats/queries/popular
Accept: application/json
Host: localhost:8080
```

###### Example response

``` json
[
    {
        "creationTime": "Tue Feb 24 10:14:05 CET 2015", 
        "duration": 1, 
        "language": "sql", 
        "occurrenceCount": 2, 
        "position": 1, 
        "statement": "SELECT * FROM hipposys:authrole WHERE jcr:path LIKE '/hippo:configuration/hippo:domains/%' AND hipposys:groups = 'everybody'"
    }, 
    {
        "creationTime": "Tue Feb 24 10:12:37 CET 2015", 
        "duration": 165, 
        "language": "sql", 
        "occurrenceCount": 1, 
        "position": 2, 
        "statement": "SELECT * FROM hipposys:initializeitem WHERE jcr:path = '/hippo:configuration/hippo:initialize/%' AND (hippo:timestamp IS NULL OR hippo:timestamp < 1424769155576)"
    }
]
```

- - -
#### **GET** `/_stats/queries/slow`

Displays the slowest queries. To see these statistics the Query statistic collection needs to be enabled.
This can be done by setting the **-Dorg.apache.jackrabbit.api.stats.ALL=true** system parameter.

###### Example request
```
GET /_stats/queries/slow
Accept: application/json
Host: localhost:8080
```

###### Example response

``` json
[
    {
        "creationTime": "Tue Feb 24 10:12:37 CET 2015", 
        "duration": 165, 
        "language": "sql", 
        "occurrenceCount": 1, 
        "position": 1, 
        "statement": "SELECT * FROM hipposys:initializeitem WHERE jcr:path = '/hippo:configuration/hippo:initialize/%' AND (hippo:timestamp IS NULL OR hippo:timestamp < 1424769155576)"
    }, 
    {
        "creationTime": "Tue Feb 24 10:12:37 CET 2015", 
        "duration": 144, 
        "language": "sql", 
        "occurrenceCount": 1, 
        "position": 2, 
        "statement": "SELECT * FROM hipposys:initializeitem WHERE jcr:path = '/hippo:configuration/hippo:initialize/%' AND hippo:status = 'pending' ORDER BY hippo:sequence ASC"
    }
]
```