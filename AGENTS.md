<!-- BEGIN:monorepo-agent-rules -->
# Monorepo: `apps/web` (Next.js) + `apps/api` (NestJS)

## Estrutura

- `apps/web`: app React com Next.js
- `apps/api`: API com NestJS

## Comandos (rodar na raiz)

- Web:
  - `pnpm dev:web`
  - `pnpm build:web`
  - `pnpm start:web`
  - `pnpm lint:web`
- API:
  - `pnpm dev:api`
  - `pnpm build:api`
  - `pnpm start:api`
  - `pnpm lint:api`
  - `pnpm test:api`

## Frontend (`apps/web`)

- **Atomic Design**: organizar componentes por camadas (ex: `atoms/`, `molecules/`, `organisms/`, `templates/`, `pages/`), mantendo responsabilidade única e reuso.
- **Tailwind**: preferir Tailwind para estilização; manter consistência (tokens/escala do projeto) e acessibilidade.
- **Testes obrigatórios**: todo componente novo/alterado precisa ter **pelo menos 1 teste** cobrindo o **uso essencial** (renderização + comportamento/props principais). PR sem teste: não merge.

## Backend (`apps/api`)

- **REST first**: rotas e contratos aderentes a REST (recursos, verbos HTTP corretos, status codes consistentes, payloads previsíveis).
- **Validação e erros**: validar input, responder erros de forma consistente, sem vazar detalhes internos.

## Git (workspace todo)

- **Conventional Commits obrigatório** para `apps/web` e `apps/api`.
  - Formato: `type(scope): subject`
  - Tipos comuns: `feat`, `fix`, `chore`, `refactor`, `test`, `docs`, `ci`
  - `scope` recomendado: `web`, `api`, `repo`
<!-- END:monorepo-agent-rules -->
