# The POST math/div endpoint Http Docs
This end point returns the reminder to numbers, `arg2` divided by `arg1` and returns it in the body

## Authorization
* Basic auth required ("basic-auth" scheme) eg "Basic YWRtaW46cGFzc3dvcmQ="  

## Request Body
* Content-type: "application/json" ONLY
* Body:  
```json
    "arg1": <number>,
    "arg2": <number>
```
`arg1`: The dividend(first number) (can be a Int or Double)  
`arg2`: The divisor(second number) (can be Int or Double)

## Response:
* On success (200): The quotient of `arg1` and `arg2` will be returned   
Keep in mind. This endpoint **ONLY RETURNS INT's**
  * `400 BadRequest`: Missing an argument (`arg1` or `arg2`) or invalid number format eg "11"


## Examples


### Request 
```
POST /math/mod HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: text/plain; charset=UTF-8

{
  "arg1": 11, 
  "arg2": 3
}

```

### Response 
```
HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8

2  
```

### Request | Missing an argument
```
POST /math/mod HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: application/json

{
  "arg1": 5, 
  // `arg2` is missing here
}

```

### Response | Missing an argument

```
HTTP/1.1 400 Bad Request
Content-Type: text/plain; charset=UTF-8

arg2 // This is the missing argument
```


### Request | Bad format
```
POST /math/mod HTTP/1.1
Authorization: Basic <base64_encoded_credentials>
Content-Type: application/json

{
  "arg1": 5, 
  "arg2": "10" // The server only excepts Int's or Double's, therefor a String is invalid 
}

```

### Response | Missing an argument

```
HTTP/1.1 400 Bad Request
Content-Type: text/plain; charset=UTF-8

numberFormatError // This is meant to be the type of error that occurred. Aka a *numberFormatError*
```





