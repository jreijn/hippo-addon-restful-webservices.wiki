The Hippo CMS content repository REST API allows external applications to interface with the Hippo Repository instance. Requests are made using HTTP and requests are used to request information from the repository, store new data, and perform queries of the information stored within the content repository.

Requests to the API can be categorised by the different areas of the Hippo Repository system that you are accessing, and the HTTP method used to send the request. Different methods imply different operations, for example retrieval of information from the repository is typically handled by the GET operation, while updates are handled by either a POST or PUT request. There are some differences between the information that must be supplied for the different methods. For a guide to the basic HTTP methods and request structure, see Request Format and Responses.

For nearly all operations, the submitted data, and the returned data structure, is defined within a JavaScript Object Notation (JSON) object. Basic information on the content and data types for JSON are provided in JSON Basics.

Errors when accessing the Hippo CMS content repository Rest API are reported using standard HTTP Status Codes. A guide to the generic codes returned by the API are provided in HTTP Status Codes.

When accessing specific areas of the Hippo CMS content repository REST API, specific information and examples on the HTTP methods and request, JSON structures, and error codes are provided.