# How to run

Required `docker` and `docker-compose`.

Docker compose is set up to run the app and the keycloak instance together, then just run the command:
```shell
docker-compose up
```

To run the entire project (without the identity-app), see [docker-local-setup](https://github.com/shopping-api/docker-local-setup)

# Info

Retrieve the app info with the endpoint:
```
http://localhost:8181/identity/private/info
```

# Health check

Check the app health on the endpoint:
```
http://localhost:8181/identity/private/health
```

# Metrics

Check the app metrics on the endpoint:
```
http://localhost:8181/identity/private/metrics
```

# Swagger

Swagger is enabled and are locally accessible on:
 ```
http://localhost:8181/identity/swagger-ui/index.html
```
