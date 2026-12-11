# Documentation

Notes techniques personnelles sur le développement backend, l'architecture et les bases de données.

## Architecture et patterns

- [Clean Architecture](patterns/clean-architecture.md)
- [Idempotence](patterns/idempotence.md)
- [Transactional Outbox](patterns/transactional-outbox.md)
- [Exigences fonctionnelles vs non fonctionnelles](fonctionnel-vs-non-fonctionnel.md)

## Domain-Driven Design

- [Le modèle de domaine](domain-driven-development/ddd-modèle-de-domaine.md)
- [Fermeture des opérations (value objects, entités)](domain-driven-development/ddd-fermeture-des-opérations.md)
- [Agrégats légers](domain-driven-development/ddd-aggrégats-légers.md)
- [Événements de domaine](domain-driven-development/ddd-évènements-de-domaine.md)
- [Événements d'intégration](domain-driven-development/ddd-évènements-d-integration.md)

## Programmation orientée objet

- [Conception orientée objet (cohésion, couplage)](programmation-orienté-objet/conception.md)
- [Principes GRASP](programmation-orienté-objet/principes-grasp.md)
- [Principes SOLID](programmation-orienté-objet/principes-solid.md)

## Résilience

- [Retry](resilience/retry.md)
- [Circuit Breaker](resilience/circuit-breaker.md)
- [Rate Limiting](resilience/rate-limit.md)
- [Bulkhead](resilience/bulkhead.md)

## Bases de données

- [PostgreSQL](databases/postgresql.md)
- [PostgreSQL Survival Guide](databases/pg-survival-guide.md)
- [Optimisation des requêtes SQL](databases/optimisation-requête-sql.md)
- [Verrous optimistes et pessimistes](databases/sql-locks.md)

## Messaging

- [Kafka (et comparaison avec RabbitMQ)](kafka.md)

## JavaScript / Node.js

- [Closures](javascript/js-closures.md)
- [Tests d'égalité](javascript/js-sameness.md)
- [Streams et backpressure en Node.js](javascript/js-node-streams-and-backpressure.md)

## TypeScript

- [Types utilitaires](typescript/ts-utility-types-cheatsheet.md)
- [Manipulation de types](typescript/ts-type-manipulation.md)
- [`void` vs `never`](typescript/ts-diff-void-vs-never.md)

## Sécurité

- [URLs signées](signed-urls.md)
