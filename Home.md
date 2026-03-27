# Sistema de Gestão de Leads com Dashboard Analítico

Wiki inicial do projeto `ABP3-Sistema-Gestao-Leads`, mantido pela equipe `ErrorSquad-ABP` para o ABP 2026-1 do 3º DSM da FATEC Jacareí.

## Visão rápida

- parceiro: `1000 Valle Multimarcas`
- frontend: `Next.js`
- backend: `NestJS`
- banco: `PostgreSQL`
- estratégia de repositório: `single repository`
- arquitetura do backend: `monólito modular` com `DDD` e `Clean Architecture`

## Objetivo da solução

Desenvolver um sistema web para gestão de leads comerciais, negociação e dashboards operacionais/analíticos, com foco em:

- consistência relacional;
- regras de negócio explícitas;
- RBAC no backend;
- rastreabilidade operacional;
- capacidade de evolução ao longo das sprints.

## Estado atual da base

O projeto já possui uma fundação técnica e documental inicial pronta para o desenvolvimento incremental:

- `front` em `Next.js` e `back` em `NestJS`;
- quality gate com `Biome`, `ESLint` e `TypeScript`;
- estratégia SQL versionada com `migrations` e `seeds`;
- governança de branches, commits e pull requests;
- product backlog reorganizado por épicos e user stories;
- artefatos da Sprint 1 formalizados em planning, goal e backlog.

## Navegação

- [[Architecture]]
- [[Frontend-Next]]
- [[Backend-Nest]]
- [[Product-Backlog]]
- [[Sprint-Planning]]
- [[Sprint-Goal]]
- [[Sprint-Backlog]]
- [[API-and-Contracts]]
- [[Data-and-SQL]]
- [[Quality-and-Governance]]
- [[Agile]]

## Time

| Papel | Responsável |
| --- | --- |
| Product Owner | Leonardo da Silva Irineu |
| Tech Lead | Leonardo da Silva Irineu |
| Scrum Master | João Victor Lopes Rosa |
| Responsável Técnico | João Victor Lopes Rosa |
| Time de Desenvolvimento | Demais membros da organização `ErrorSquad-ABP` |

## Fonte de verdade

Esta Wiki resume o estado atual do projeto, mas a documentação versionada no repositório continua sendo a fonte primária:

- README do repo: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads
- docs do projeto: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/tree/main/docs
- backlog do produto: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/agile/product-backlog.md
- sprint planning: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/agile/sprint-planning.md
