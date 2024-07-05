# GET /crypt/encrypt/{algorithm}
This endpoint encrypts a message using a provided key and algorithm.

## Authorization
* Basic auth required ("basic-auth" scheme)

## Path Parameters:
* {algorithm} (required): This is the algorithm used for key generation. Currently only "aes" is supported

## Request Body:
```json
{
  "key": "<comma-separated string representing the secret key>",  
  "message": "<message to be encrypted>"                       
}
```

## Response:
* On success (200): A comma-separated string representing the encrypted message
* On error: An HTTP status code and message:
 * `404 NotFound`: The provided algorithm is not supported ("algorithmUnknown").
 * `400 BadRequest`: Invalid key or message format ("BadPadding").

## Examples:

### Request | Successful Encryption
```
POST /crypt/encrypt/aes HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: application/json

{
  "key": "123,45,67,89,...", // Replace with your actual key!
  "message": "This is a secret message!"
}
```

### Response | Successful Encryption
```
HTTP/1.1 200 OK
Content-Type: text/plain

-12,78,102,-34,...
```

### Request | Unsupported Algorithm
```
POST /crypt/encrypt/RANDOM_ALGORITHM HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: application/json

{
  "key": "123,45,67,89,...", // Replace with your actual key!
  "message": "This is a secret message!"
}
```

### Response | Unsupported Algorithm
```
HTTP/1.1 404 Not Found
Content-Type: text/plain

algorithmUnknown
```

### Request | Invalid Key or Message Format 
```
POST /crypt/encrypt/aes HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: application/json

{
  "key": "invalid_key_format", // This happens if you edit or tamper with the key
  "message": "This is a secret message!"
}
```

### Response | Invalid Key or Message Format 
```
HTTP/1.1 400 Bad Request
Content-Type: text/plain

BadPadding
```

