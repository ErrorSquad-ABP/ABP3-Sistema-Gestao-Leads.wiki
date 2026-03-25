# Product Backlog

## Visão geral

O product backlog do projeto foi reorganizado para o formato de épicos e `User Stories`, alinhando planejamento ágil, dependências técnicas e valor de negócio.

Essa estrutura evita uma lista plana de itens e facilita:

- planejamento de sprint;
- refinamento do escopo;
- rastreabilidade com requisitos do ABP;
- comunicação entre produto, liderança técnica e time.

## Mapa atual de épicos

| Épico | Foco principal |
| --- | --- |
| `EP-01` | Identidade e Acesso |
| `EP-02` | Estrutura Organizacional |
| `EP-03` | Clientes e Leads |
| `EP-04` | Negociações |
| `EP-05` | Dashboards e Filtros |
| `EP-06` | Auditoria e Entrega Final |

## Ordem crítica de implementação

1. `EP-01` para autenticação e RBAC
2. `EP-02` para usuários, equipes e lojas
3. `EP-03` para clientes e leads
4. `EP-04` para negociações e histórico
5. `EP-05` para dashboards e filtros temporais
6. `EP-06` para auditoria, documentação final e hardening

## Sequência sugerida por sprint

- Sprint 1: `EP-01`, `EP-02` e `EP-03`
- Sprint 2: `EP-04` e parte operacional de `EP-05`
- Sprint 3: parte analítica de `EP-05` e `EP-06`
- Contínuo: segurança, desempenho, estabilidade e atualização documental

## Fonte de verdade

O detalhamento completo das histórias está no repositório:

- product backlog: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/agile/product-backlog.md
- visão ágil: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/agile/README.md
- sprints: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/agile/sprints.md
