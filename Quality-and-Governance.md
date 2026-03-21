# Quality and Governance

## Quality gate local

Antes de abrir PR, o fluxo esperado é:

1. `npm run format`
2. `npm run lint`
3. `npm run typecheck`
4. `npm run lint:eslint`
5. `npm run build`

## CI

O workflow `Quality Gate` valida:

1. `guard:root-package`
2. `format:check`
3. `lint:check`
4. `typecheck`
5. `lint:eslint`
6. `build`

## Branch strategy

- `main`: baseline estável
- `develop`: integração contínua da equipe
- `feature/*`, `fix/*`, `refactor/*`, `chore/*`: trabalho diário

Regras importantes:

- PR para `main` sai de `develop`
- `main` exige validação e aprovação
- liderança técnica centraliza a aprovação/merge final

## Segurança e apoio

- Biome para formatação e lint base
- ESLint para qualidade complementar e segurança
- Snyk via extensão do VS Code

## Referências no repo

- qualidade: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/quality/README.md
- contribuição: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/CONTRIBUTING.md
