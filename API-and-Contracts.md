# API and Contracts

## Direção inicial

A API é separada do frontend e deve expor contratos claros para:

- autenticação;
- usuários;
- equipes;
- lojas;
- clientes;
- leads;
- negociações;
- dashboards;
- logs de auditoria.

## Convenções

- prefixo inicial sugerido: `/api/v1`
- JWT nas rotas protegidas
- RBAC no backend
- filtros temporais validados no servidor
- Swagger como documentação técnica inicial
- separação entre recursos transacionais e analíticos quando necessário

## Princípios

- controller é adaptação HTTP, não núcleo da regra de negócio;
- contratos devem ser previsíveis e estáveis;
- frontend consome a API por `HTTP/JSON`, sem acesso direto a banco.
- erros e respostas devem manter formato consistente;
- paginação e filtros devem ser explícitos.

## Referência no repo

- https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/api/README.md
- https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/backend-request-flow.md
