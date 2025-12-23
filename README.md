# E-commerce / Business Platform (Core Generic)

## Objective
Build a **generic business platform** that can serve any type of domain (e-commerce, SaaS, B2B) and evolve into microservices.

## Technical Assumptions
- Java 21 LTS
- Spring Boot 3.3+
- REST first, domain events for decoupling
- Docker Compose local
- Observability from day one
- Database per module (schema ownership)

## Next Steps
1. Create minimal infrastructure (Postgres, Keycloak)
2. Implement identity-service module
3. Document decisions and flows
4. Evolve to order → payment → notification flow
