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

Se qualquer etapa falhar, o status `validate` falha e o merge fica bloqueado nas branches protegidas.

## Política do repositório único

O `package.json` da raiz existe apenas para `tooling` e scripts de orquestração. Dependências de aplicação devem ser instaladas por workspace:

- frontend: `npm i <pacote> -w front`
- backend: `npm i <pacote> -w back`

O CI protege isso com `guard:root-package`.

## Branch strategy

- `main`: baseline estável
- `develop`: integração contínua da equipe
- `feat/*`, `fix/*`, `docs/*`, `refactor/*`, `chore/*`, `ci/*`, `build/*`, `style/*`, `perf/*`, `test/*`, `revert/*`: trabalho diário

Regras importantes:

- `develop` e `main` aceitam mudanças apenas por pull request
- push direto e force-push em `develop` e `main` são bloqueados
- PR para `main` sai exclusivamente de `develop`
- `main` exige `validate` e aprovação de `CODEOWNERS`
- `develop` também depende de `validate`
- `@JV-L0pes` e `@Leo-Slv` possuem bypass apenas sobre exigências de pull request na `main`, sem liberar push direto

## Segurança e apoio

- Biome para formatação e lint base
- ESLint para qualidade complementar e segurança
- Snyk via extensão do VS Code

## Convenções obrigatórias

As mensagens de commit seguem `Conventional Commits` e os nomes das branches seguem o mesmo vocabulário-base.

Exemplos válidos:

- branch: `feat/auth-jwt`
- branch: `docs/product-backlog-epics`
- commit: `feat(auth): add jwt login flow`
- commit: `docs(agile): restructure product backlog by epics`

## Referências no repo

- qualidade: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/docs/quality/README.md
- contribuição: https://github.com/ErrorSquad-ABP/ABP3-Sistema-Gestao-Leads/blob/main/CONTRIBUTING.md
