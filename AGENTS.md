<!-- BEGIN:monorepo-agent-rules -->
# Monorepo: `apps/web` (Next.js) + `apps/api` (NestJS)

## Estrutura

- `apps/web`: app React com Next.js
- `apps/api`: API com NestJS

## Comandos (rodar na raiz)

- Workspace:
 - `pnpm dev` (alias `pnpm dev:web`)
 - `pnpm build` (build recursivo)
 - `pnpm lint` (lint recursivo)
 - `pnpm typecheck` (typecheck recursivo)
 - `pnpm test` (test recursivo)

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
- **Tailwind + consistência**: use tokens/escala do projeto; evite valores “soltos” e efeitos aleatórios. Sempre prever `loading`, `empty`, `error`, `disabled`, `success` quando aplicável.
- **Acessibilidade**: foco visível, labels/`aria-label` quando necessário, semântica HTML correta (`<button>` vs `<a>`), contraste adequado.
- **shadcn/ui + Magic UI (quando usado)**: prefira compor com shadcn/ui (Button/Input/Dialog/Form etc.). Use Magic UI como camada visual/efeitos; evite duplicar componentes base (wrap em vez de criar “outro botão”).
- **Next.js**: prefira Server Components; use `"use client"` só quando necessário. Evite lógica excessiva em páginas; extraia para componentes/hooks/services.
- **Testes obrigatórios**: todo componente novo/alterado precisa ter **pelo menos 1 teste** cobrindo o **uso essencial** (render + comportamento/props principais). PR sem teste: não merge.

## Backend (`apps/api`)

- **REST first**: rotas e contratos aderentes a REST (recursos, verbos HTTP corretos, status codes consistentes, payloads previsíveis).
- **Arquitetura NestJS**: separe controller/service/dto/module; regra de negócio fora do controller; use pipes/guards/interceptors/filters de forma reutilizável.
- **Validação e erros**: validar input e parâmetros; tratar exceções de forma padronizada e consistente, sem vazar detalhes internos.

## Git (workspace todo)

- **Conventional Commits obrigatório** para `apps/web` e `apps/api`.
  - Formato: `type(scope): subject`
  - Tipos comuns: `feat`, `fix`, `chore`, `refactor`, `test`, `docs`, `ci`
  - `scope` recomendado: `web`, `api`, `repo`

## Docs/Referências (regra do workspace)

- Ao lidar com bibliotecas/frameworks/APIs externas/configuração/exemplos, **consultar Context7** antes (docs atuais e específicas de versão).
<!-- END:monorepo-agent-rules -->
