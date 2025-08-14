# How to run

Required `docker` and `docker-compose`.

Docker compose is set up to run the app and the keycloak instance together, then just run the command:
```shell
docker-compose up
```

To run the entire project (without the identity-app), see [docker-local-setup](https://github.com/shopping-api/docker-local-setup)

The project runs on `http://localhost:8181`

# Info

Retrieve the app info with the endpoint:
```
GET /identity/private/info
```

# Health check

Check the app health on the endpoint:
```
GET /identity/private/health
```

# Metrics

Check the app metrics on the endpoint:
```
GET /identity/private/metrics
```

# Swagger

Swagger is enabled and are locally accessible on your browser on:
 ```
http://localhost:8181/identity/swagger-ui/index.html
```

---
# Api Documentation

The Identity app provides endpoint to make login and create new users. 

## login

The below endpoint is provided for login:
```
POST /identity/v1/auth
```

Request body:
```json
{
     "username": "",
     "password": ""
}
```

If successfully logged in, the response looks like:
```json
{
	"tokenType": "Bearer",
	"token": "token"
}
```

Errors might return `400`, `401` or `500` response status code

## Register user

The below endpoint is provided to register a new user:
```
POST /identity/v1/users
```
Request body:
```json
{
	"username": "",
	"password": "",
	"repeatPassword": "",
	"lastName": "",
	"firstName": "",
	"email": "",
	"userType": ""
}
```

Client type should be `CLIENT` or `SUPPORT`.

A successfully registration will return `204` response status code.

Errors might return `400` or `500` response status code

