# Data and SQL

## Estratégia adotada

O projeto diferencia claramente:

- `infra/db/init`: bootstrap do container PostgreSQL
- `infra/db/migrations`: evolução estrutural em SQL versionado
- `infra/db/seeds`: dados de referência versionados
- `infra/db/scripts`: automações auxiliares para aplicação controlada
- `lead_management.schema_migrations`: rastreio do que já foi aplicado

## Objetivo

Evitar divergência entre ambientes da equipe e manter `DDL` e `DML` explícitos desde a base.

## Regras

- novas mudanças estruturais entram em novas migrations;
- migrations compartilhadas não devem ser reescritas;
- seeds devem ser controlados e reprodutíveis;
- o banco deve continuar subindo via Docker Compose.
- o modelo lógico e o DER devem acompanhar a evolução das migrations.

## Situação atual

- migration base: `001_initial_schema.sql`
- script de aplicação: `apply-migrations.sh`
- convenção documentada no repositório
- serviço `db-migrate` no Docker Compose para aplicar pendências de forma previsível

## Referências no repo

- dados e modelagem: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/data/README.md
- infraestrutura de banco: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/infra/db/README.md
