# The POST math/add endpoint Http Docs
This end point adds to numbers, `arg1` and `arg2` together and returns them in a the body


## Authorization
* Basic auth required ("basic-auth" scheme) eg "Basic YWRtaW46cGFzc3dvcmQ="  

## Request Body
* Content-type: "application/json" ONLY
* Body:  
```json
    "arg1": <number>,
    "arg2": <number>
```
`arg1`: The addend(first number) (can be a Int or Double)  
`arg2`: The other addend(second number) (can be Int or Double)

## Response:
* On success (200): The sum of `arg1` and `arg2` will be returned   
Keep in mind. If the answer is a whole number (11.0) the sever will attempt to round down to a Int. Else the answer will always be a Double 
* On errors: An HTTP status code and message:
  * `400 BadRequest`: Missing an argument (`arg1` or `arg2`) or invalid number format eg "11"


## Examples

### Request | If answer can be rounded to a Int
```kt
POST /math/add HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: application/json

{
  "arg1": 5.2,
  "arg2": 3.8
}

```

### Response | If answer can be rounded to a Int

```kt
HTTP/1.1 200 OK
Content-Type: application/json

9  // Rounded to nearest Int
```

### Request | If answer can not be rounded to a Int
```kt
POST /math/add HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: text/plain; charset=UTF-8

{
  "arg1": 5, // You can also use Int's and Double's together like this 
  "arg2": 3.8
}

```

### Response | If answer can not be rounded to a Int
```kt
HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8

8.8  // Kept as a Double
```

### Request | Missing an argument
```kt
POST /math/add HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: application/json

{
  "arg1": 5, 
  // `arg2` is missing here
}

```

### Response | Missing an argument

```kt
HTTP/1.1 400 Bad Request
Content-Type: text/plain; charset=UTF-8

arg2 // This is the missing argument
```


### Request | Bad format
```kt
POST /math/add HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: application/json

{
  "arg1": 5, 
  "arg2": "10" // The server only excepts Int's or Double's, therefor a String is invalid 
}

```

### Response | Missing an argument

```kt
HTTP/1.1 400 Bad Request
Content-Type: text/plain; charset=UTF-8

numberFormatError // This is meant to be the type of error that occurred. Aka a *numberFormatError*
```





