# JWT Authentication Service

## Project Overview

* Developed a JWT Authentication Service using Spring Boot.
* Authenticates users using Basic Authentication.
* Generates and returns a JWT token.
* REST endpoint returns the token in JSON format.

## Technologies Used

* Java 17
* Spring Boot
* Spring Security
* JWT (JJWT)
* Maven
* Git & GitHub

## REST Endpoint

**Method:** GET

```
/authenticate
```

### Example Request

```bash
curl -u user:pwd http://localhost:8091/authenticate
```

### Sample Response

```json
{
  "token":"<generated_jwt_token>"
}
```

## Features

* Basic Authentication
* JWT Token Generation
* Secure REST API
* JSON Response

## Author

* Harini T
