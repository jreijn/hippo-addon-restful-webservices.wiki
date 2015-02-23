### /_stats
The _stats resource returns a JSON object containing the statistics for the running server.

#### **GET** `/_stats/repository`

Display all statistics about the repository instance; nr of sessions, queries, bundle operations

###### URL
http://host:port/cms/rest/api/_stats/repository
###### Parameters

###### Response
[](#)


###### Errors
| Status Code | Reason      | Response Model |
|-------------|-------------|----------------|


- - -
#### **GET** `/_stats/repository/type/{key}`
##### getInstanceInformationByKey 

Display specific statistics based on the key about the repository instance


###### URL
http://host:port/cms/rest/api/_stats/repository/type/{key}
###### Parameters
- path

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
        <td></td>
        <td>string</td>
    </tr>
</table>

###### Response
[](#)


###### Errors
| Status Code | Reason      | Response Model |
|-------------|-------------|----------------|


- - -
#### **GET** `/_stats/queries/popular`
##### getPopularQueries 

Displays the most popular queries
Query stats collection needs to be enabled

###### URL
http://host:port/cms/rest/api/_stats/queries/popular
###### Parameters

###### Response
[](#)


###### Errors
| Status Code | Reason      | Response Model |
|-------------|-------------|----------------|


- - -
#### **GET** `/_stats/queries/slow`
##### getSlowQueries 

Displays the slowest queries
Query stats collection needs to be enabled

###### URL
http://host:port/cms/rest/api/_stats/queries/slow
###### Parameters

###### Response
[](#)


###### Errors
| Status Code | Reason      | Response Model |
|-------------|-------------|----------------|
