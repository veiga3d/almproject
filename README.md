# C4 — Nível 2: Containers

```mermaid
flowchart TB
 U["Comerciante<br/>[Person]"] -->|"HTTPS + JWT"| G
 I["Keycloak<br/>[External System]"]
 U -->|"OIDC"| I
 subgraph S["Sistema de Fluxo de Caixa"]
  G["API Gateway<br/>[Container: Spring Cloud Gateway]"]
  E["Financial Entry Service<br/>[Container: Java/Spring Boot]<br/>Registro + publishing"]
  C["Daily Consolidation Service<br/>[Container: Java/Spring Boot]<br/>Apuração + consulta"]
  ED[("Entry DB<br/>[Container: PostgreSQL]<br/>Entries + Outbox + Idempotency")]
  CD[("Consolidation DB<br/>[Container: PostgreSQL]<br/>Balances + Inbox")]
  K[("Event Broker<br/>[Container: Kafka]")]
  G -->|"HTTPS / REST"| E
  G -->|"HTTPS / REST"| C
  E -->|"SQL / ACID"| ED
  E -->|"Kafka / evento v1"| K
  K -->|"Kafka / consumer group"| C
  C -->|"SQL / ACID"| CD
 end
 G -.->|"JWKS"| I
 E -.->|"JWKS"| I
 C -.->|"JWKS"| I
 O["Observabilidade<br/>[External platform]"]
 G -.->|"Telemetria"| O
 E -.->|"Telemetria"| O
 C -.->|"Telemetria"| O
```

Cada banco e serviço constitui unidade independente de implantação. Nenhum serviço acessa o banco do outro. O publisher e consumidor internos serão detalhados nos componentes.
