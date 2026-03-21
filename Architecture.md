# Architecture

## Visão geral

O projeto adota `single repository` com duas aplicações separadas:

- `front`: aplicação web em `Next.js`
- `back`: aplicação de API em `NestJS`

As duas aplicações se comunicam exclusivamente por `HTTP/JSON`.

## Padrão arquitetural do backend

O backend seguirá `Monólito Modular` com `Arquitetura em Camadas`, mantendo:

- `presentation/controllers`
- `application/use-cases`
- `domain`
- `infrastructure` por módulo
- `shared` apenas para preocupações transversais reais

## Diretrizes principais

- autorização sempre no backend;
- contratos explícitos entre frontend e API;
- baixo acoplamento entre módulos;
- nada de pasta `src/infrastructure` global no backend;
- nada de regra de negócio em controller, página ou componente visual.

## Crescimento previsto

1. consolidar módulos centrais do domínio;
2. escalar leituras analíticas com SQL, índices e materializações quando necessário;
3. introduzir jobs, filas e cache apenas quando houver necessidade real;
4. evitar microserviços prematuros.

## Referência no repo

- https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/README.md
