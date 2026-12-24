# Metis Website (`metis-website`)

Website estático do projeto **Metis** (`https://metis.sabara.app.br`), desenvolvido com **Astro 7**, **TypeScript**, **MDX**, **Zod** e busca estática via **Pagefind**. A interface é baseada no tema [`astro-haze`](https://github.com/kpab/astro-haze) (licença MIT), com estilização baseada em _CSS Custom Properties_ e estética _glassmorphism_ acessível.

---

## Principais Recursos

- **Geração estática (SSG) com Astro 7:** páginas pré-renderizadas com mínimo de JavaScript no cliente e suporte a Markdown e MDX.
- **Coleções tipadas com Zod (`src/content.config.ts`):**
  - `blog` (`src/content/blog/`): artigos com paginação, tags, sumário (ToC), tempo de leitura e navegação anterior/próximo.
  - `projects` (`src/content/projects/`): estudos de caso e portfólio com paginação, tecnologias e galerias.
  - `landing` (`src/content/landing/`): dados estruturados em JSON/YAML para seções de landing page.
- **Busca estática com Pagefind (`astro-pagefind`):** índice gerado no build e acionado pelo cabeçalho ou atalho de teclado (`⌘K`).
- **SEO, RSS e Sitemap:** geração automática de `/rss.xml`, `/sitemap-index.xml` (`@astrojs/sitemap`), `/manifest.webmanifest` e metadados Open Graph.
- **Otimização de imagens:** conversão automática de imagens locais em `src/assets/` para **AVIF** e **WebP** com `sharp` via `astro:assets`.
- **Acessibilidade e temas:** suporte a modo claro/escuro, foco visível por teclado, marcos semânticos (_landmarks_) e respeito a `prefers-reduced-motion` e `prefers-reduced-transparency`.

---

## Stack Tecnológica

- **Framework:** Astro 7 (`@astrojs/mdx`, `@astrojs/rss`, `@astrojs/sitemap`)
- **Linguagem:** TypeScript
- **Validação de Conteúdo:** Zod
- **Busca Estática:** `astro-pagefind`
- **Estilização:** CSS nativo com design tokens (`src/styles/tokens.css`, `glass.css`, `global.css`)
- **Qualidade e Automação:** ESLint, Prettier, Husky, Commitlint e `semantic-release`

---

## Pré-requisitos

- **Node.js:** `^26.13` (conforme `engines.node` em `package.json`)
- **npm**

---

## Configuração e Execução Local

1. Instale as dependências:

   ```bash
   npm install
   ```

2. Inicie o servidor de desenvolvimento (configurado em `astro.config.mjs` na porta `3000`):

   ```bash
   npm run dev
   ```

3. Para gerar o build estático de produção (saída em `dist/`, incluindo o índice do Pagefind):

   ```bash
   npm run build
   ```

   > **Dica:** o índice de busca do Pagefind é criado durante `npm run build`. Execute um build ao menos uma vez caso queira testar a busca localmente em desenvolvimento.

---

## Scripts Disponíveis

| Script                 | Descrição                                                                             |
| :--------------------- | :------------------------------------------------------------------------------------ |
| `npm run dev`          | Inicia o servidor de desenvolvimento do Astro (`http://localhost:3000`)               |
| `npm run build`        | Gera o site estático de produção em `dist/` e indexa o Pagefind                       |
| `npm run preview`      | Pré-visualiza localmente o build gerado em `dist/`                                    |
| `npm run check`        | Executa diagnósticos do Astro (`astro check`) e verificação de tipos (`tsc --noEmit`) |
| `npm run lint`         | Executa análise estática com ESLint                                                   |
| `npm run format`       | Formata os arquivos com Prettier                                                      |
| `npm run format:check` | Verifica a formatação com Prettier sem alterar arquivos                               |
| `npm run test`         | Script acionado pelo hook `pre-commit` do Husky                                       |
| `npm run sync:version` | Sincroniza a versão do `package.json` via `scripts/sync-version.js`                   |
| `npm run update`       | Atualiza dependências do projeto                                                      |
| `npm run upgrade:deps` | Verifica e atualiza versões de dependências interativamente                           |

---

## Estrutura do Projeto

```text
metis-website/
├── .github/workflows/    # Automação de versionamento (auto-version.yaml)
├── .husky/               # Git hooks (pre-commit e commit-msg)
├── docs/                 # Documentação arquitetural e regras de negócio
├── public/               # Arquivos estáticos servidos diretamente
├── resources/            # Configurações auxiliares, dicionário, autores e textos base
├── scripts/              # Scripts de manutenção e sincronização de versão
├── src/
│   ├── components/       # Componentes organizados por domínio (blog, common, landing, portfolio, ui)
│   ├── content/          # Coleções de conteúdo (blog, landing, projects)
│   ├── layouts/          # Layout HTML base
│   ├── lib/              # Helpers de conteúdo e URL (withBase)
│   ├── pages/            # Rotas (/, /about/, /blog/, /work/, /tags/, /rss.xml, /manifest.webmanifest)
│   ├── styles/           # Tokens CSS, estilos glass e globais
│   ├── content.config.ts # Schemas Zod das coleções de conteúdo
│   └── site.config.ts    # Configurações globais de navegação, idioma, tema e feature flags
├── astro.config.mjs      # Configuração do Astro (site, output static, integrações e porta)
└── package.json
```

---

## Configuração Principal

- **`astro.config.mjs`:** define a URL de produção (`https://metis.sabara.app.br`), `base: '/'`, `output: 'static'`, `trailingSlash: 'always'` e integrações ativas.
- **`src/site.config.ts`:** centraliza idioma (`pt-br`), navegação principal, _feature flags_ (`blog`, `portfolio`, `landing`, `rss`, `sitemap`, `search`), links sociais e opções de paginação.
- **`src/styles/tokens.css`:** define tokens de cores, tipografia, espaçamento e raios de borda.

---

## Documentação e Créditos

- [Arquitetura](./docs/ARCHITECTURE.md)
- [Regras de Negócio](./docs/BUSINESS-RULES.md)
- [Changelog](./CHANGELOG.md)
- [Licença](./LICENSE)

**Créditos do tema base:** estrutura visual e sistema de componentes inicialmente derivados do tema [`astro-haze`](https://github.com/kpab/astro-haze) por `kpab`, distribuído sob a licença MIT.
