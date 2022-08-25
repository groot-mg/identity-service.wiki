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

 ```
POST /identity/auth
```

Request body:
```
```



## Register user