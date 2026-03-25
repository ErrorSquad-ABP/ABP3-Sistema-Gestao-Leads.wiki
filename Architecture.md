# Architecture

## Visão geral

O projeto adota `single repository` com duas aplicações separadas:

- `front`: aplicação web em `Next.js`
- `back`: aplicação de API em `NestJS`

As duas aplicações se comunicam exclusivamente por `HTTP/JSON`.

## Padrão arquitetural do backend

O backend está estruturado como `Monólito Modular`, combinando `DDD` e `Clean Architecture`. A organização por módulo preserva fronteiras claras entre domínio, casos de uso, infraestrutura e apresentação.

Cada módulo segue a linha:

- `presentation/controllers`
- `application/use-cases`
- `domain`
- `infrastructure` por módulo
- `shared` apenas para preocupações transversais reais

Essa direção foi adotada para:

- isolar regras de negócio do transporte HTTP e da persistência;
- reforçar modularidade e baixo acoplamento;
- facilitar teste, evolução e defesa técnica na banca;
- evitar microserviços prematuros.

## Diretrizes principais

- autorização sempre no backend;
- contratos explícitos entre frontend e API;
- baixo acoplamento entre módulos;
- nada de pasta `src/infrastructure` global no backend;
- nada de regra de negócio em controller, página ou componente visual.

## Guias do repositório

Os detalhes da arquitetura estão divididos em documentos específicos no repositório:

- visão principal: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/README.md
- frontend em Next.js: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/next-frontend.md
- backend em NestJS: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/nest-backend.md
- DDD e Clean Architecture: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/ddd-clean-architecture.md
- estrutura modular do backend: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/backend-module-structure.md
- building blocks de domínio: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/domain-building-blocks.md
- fluxo de requisição: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/backend-request-flow.md

## Crescimento previsto

1. consolidar módulos centrais do domínio;
2. escalar leituras analíticas com SQL, índices e materializações quando necessário;
3. introduzir jobs, filas e cache apenas quando houver necessidade real;
4. evitar microserviços prematuros.
