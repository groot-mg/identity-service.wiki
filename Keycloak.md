# How to run

Required `docker` and `docker-compose`.

For Keycloak instance only, runs docker compose command:
```shell
docker-compose up
```

To run the entire project, see [docker-local-setup](https://github.com/shopping-api/docker-local-setup)

# Health check

Health check is enabled on Keycloak to ensure the container is running on docker:
```shell
http://localhost:8180/health
```
Expected response:
```json
{
  "status": "UP",
  "checks": [
    {
      "name": "Keycloak database connections health check",
      "status": "UP"
    }
  ]
}
```

# Metrics

Metrics in prometheus format are enabled on the endpoint:
```shell
http://localhost:8180/metrics
```

# Swagger

Swagger is available on the endpoint:
```
http://localhost:8181/identity/swagger-ui/index.html
```