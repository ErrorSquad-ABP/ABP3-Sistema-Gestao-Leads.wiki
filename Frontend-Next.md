# Frontend Next

## Papel do frontend

O `front` é a aplicação web em `Next.js`, responsável pela experiência do usuário e consumo da API em `NestJS`.

O frontend não é a fonte oficial das regras de negócio. Ele deve montar a experiência web, consumir contratos estáveis da API e respeitar permissões definidas no backend.

## Direção técnica

- App Router
- `Server Components` por padrão
- `Client Components` apenas quando houver necessidade real de interação no navegador
- organização por `app`, `modules` e `shared`
- integração HTTP centralizada fora dos componentes visuais

## Regras práticas

- não duplicar regra crítica do backend;
- não esconder permissão apenas no frontend;
- centralizar integração HTTP fora dos componentes visuais;
- usar `NEXT_PUBLIC_API_URL` e `API_INTERNAL_URL` corretamente.
- priorizar composição de tela no servidor sempre que possível.

## Estrutura-base

```text
front/src/
├── app/
├── modules/
└── shared/
```

## Referências no repo

- guia rápido: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/next-frontend.md
- visão do front: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/front/README.md
- visão arquitetural: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/architecture/README.md
