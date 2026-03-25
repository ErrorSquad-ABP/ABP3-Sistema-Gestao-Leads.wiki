# Backend Nest

## Papel do backend

O `back` é a aplicação de API em `NestJS`, responsável por:

- autenticação e autorização;
- contratos HTTP;
- regras de negócio;
- integração com PostgreSQL;
- trilha de auditoria e consistência operacional.

## Por que NestJS

Nest foi adotado para reforçar:

- modularidade explícita;
- baixo acoplamento;
- uso de decorators e controllers finos;
- injeção de dependência;
- alinhamento com a arquitetura em camadas do projeto.

Além disso, o backend foi modelado para combinar `Monólito Modular`, `DDD` e `Clean Architecture`, preservando fronteiras claras entre domínio, aplicação, infraestrutura e apresentação.

## Estrutura-base esperada

```text
back/src/
├── app.module.ts
├── main.ts
├── modules/
└── shared/
```

## Regras de arquitetura

- cada módulo organiza `application`, `domain`, `infrastructure` e `presentation`;
- `shared` é somente para itens realmente transversais;
- não criar `src/app` no backend;
- não transformar o backend em agrupamento caótico por pasta técnica.
- não concentrar regra de negócio em controller ou provider de infraestrutura.

## Referências no repo

- guia do backend: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/nest-backend.md
- visão do back: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/back/README.md
- visão arquitetural: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/README.md
- DDD e Clean Architecture: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/ddd-clean-architecture.md
