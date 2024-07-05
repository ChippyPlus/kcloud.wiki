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

### //TODO

