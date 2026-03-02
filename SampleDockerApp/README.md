# SampleDockerApp

A minimal ASP.NET Core API that is built and run with Docker.

## Build Docker image

```bash
docker build -t sample-docker-app .
```

## Run container

```bash
docker run --rm -p 8080:8080 sample-docker-app
```

## Test endpoints

```bash
curl http://localhost:8080/
curl http://localhost:8080/health
```
