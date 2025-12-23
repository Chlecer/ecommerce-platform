# Technical Decisions

1. **Java 21 LTS**
   - LTS, mature tooling, comfortable for the team
2. **Spring Boot 3.3+**
   - Consolidated framework, optional WebFlux
3. **REST internal communication**
   - Simplicity, clear contracts
4. **Domain events**
   - Only when there is value (decoupling, eventual consistency)
5. **Database per module**
   - Clear ownership, independent migrations
6. **Security via OAuth2 / Keycloak**
   - Standard, auditable
