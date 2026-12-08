# Microservices Architecture Case Study

An earlier engineering project exploring service decomposition, service discovery, API gateways, containerization and deployment automation using Java and Spring Boot.

> **Status:** learning project, preserved as part of my engineering journey. The build, deployment and performance results have not been revalidated against current tooling. This repository is not presented as production-ready.

## Repository structure

| Component | Purpose |
| --- | --- |
| `car/` | Car service |
| `client/` | Client service |
| `gateway/` | API gateway module |
| `server_eureka/` | Eureka service discovery module |
| `docker/` | Service container configuration |
| `k8s/` | Kubernetes deployments, services and RBAC manifests |
| `ci/` | Jenkins pipeline |
| `performance-tests/` | JMeter test plan |
| `init.sql` | Database initialization script |
| `deploy.sh` | Deployment script |

## Architecture overview

The following diagram illustrates the intended roles of the modules rather than a verified runtime topology.

```mermaid
flowchart LR
    U[API consumer] --> G[Gateway]
    G --> C[Car service]
    G --> CL[Client service]
    G -. discovery .-> E[Eureka server]
    C -. discovery .-> E
    CL -. discovery .-> E
```

## Technology

The Maven parent defines Java 17, Spring Boot 3.2.0 and Spring Cloud 2023.0.0. The repository also includes Docker, Kubernetes, Jenkins and Apache JMeter assets.

## Local exploration

Inspect the module POMs and configuration files before running the project. With Java 17 and Maven installed, the root Maven build can be attempted using:

```sh
mvn clean verify
```

This is a starting point, not a verified installation procedure. Review all configuration, credentials, deployment targets and dependency versions before using any deployment scripts or manifests. Use an isolated development environment.

## Engineering lessons

This project explores the complexity introduced by independent services: routing, discovery, deployment coordination and operational visibility. A modular monolith can be a simpler alternative when service independence does not justify the distributed-system overhead.

## Further work

- Verify the build and document reproducible local setup.
- Review configuration and dependency security.
- Validate inter-service communication and failure behavior.
- Run the performance test plan and publish measured results with methodology.

[Back to my GitHub profile](https://github.com/drisszamani)
