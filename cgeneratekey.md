# The GET /crypt/generatekey/{algorithm} endpoint Http Docs
This endpoint creates a new key with the parameter `algorithm`

## Authorization
* Basic auth required ("basic-auth" scheme) eg "Basic YWRtaW46cGFzc3dvcmQ="  

## Path Parameters:
* `{algorithm}` (required): This is the algorithm used for key generation. Currently only "aes" is supported

## Request Body:
You will not need a body for this endpoint


## Response:

* On success(200): A comma-separated string representing the generated secret key   
* On error: An HTTP status code and message:
 * NotFound(404): The provided algorithm is not supported ("algorithmUnknown").
 
## Examples

### Request
```
GET /crypt/generatekey/aes HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
```

### Response
```
HTTP/1.1 200 OK
Content-Type: text/plain

-107,71,-14,79,-40,1,-111,-25,120... // the actual key will be random and be longer
```


### Request | If algorithm is unsupported
```
GET /crypt/generatekey/RANDOM_ALGORITHM HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
```

### RESPONSE | If algorithm is unsupported
```
HTTP/1.1 404 Not Found // cause the server could not find the requested algorithm
Content-Type text/plain; charset=UTF-8

algorithmUnknown
```


