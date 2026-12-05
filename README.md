# 📝 Blog Full Stack — Next.js 15 & Drizzle ORM

Plataforma de publicação de artigos e notícias construída com **Next.js 15**, **React 19**, **TypeScript**, **Tailwind CSS v4** e **SQLite** via **Drizzle ORM**, com autenticação baseada em JWT, painel administrativo, editor Markdown e sanitização de conteúdo.

---

## ✨ Funcionalidades e Arquitetura

- **Persistência com Drizzle ORM + SQLite (`better-sqlite3`):** modelagem relacional, migrations (`drizzle-kit migrate`) e seeds (`src/db/drizzle/seed.ts`).
- **Autenticação e Segurança:**
  - Tokens **JWT** assinados com `jose` e armazenados em cookie de sessão.
  - Hashing de senhas com `bcryptjs` (`src/utils/generate-hashed-password.ts`).
  - Validação de dados com **Zod** e sanitização de HTML/Markdown com `sanitize-html` e `rehype-sanitize`.
- **Editor & Renderização Markdown:** criação e edição com `@uiw/react-md-editor` e exibição segura com `react-markdown` + `remark-gfm`.
- **Arquitetura em Camadas:** organização em `models/`, `dto/`, `repositories/` (padrão Repository com implementações Drizzle e JSON), `lib/` e `utils/`.

---

## 🧰 Tecnologias

- **Framework & UI:** Next.js 15 (Turbopack), React 19, TypeScript, Tailwind CSS v4, Lucide React
- **Banco de Dados:** SQLite (`better-sqlite3`), Drizzle ORM, Drizzle Kit
- **Segurança & Validação:** `jose` (JWT), `bcryptjs`, `zod`, `sanitize-html`, `rehype-sanitize`
- **Conteúdo:** `@uiw/react-md-editor`, `react-markdown`, `remark-gfm`, `slugify`

---

## ⚙️ Como Executar Localmente

```bash
# 1. Clone o repositório e instale as dependências
git clone https://github.com/Cryslash/blog-next.js.git
cd blog-next.js
npm install

# 2. Configure as variáveis de ambiente usando .env.local-EXAMPLE como base
cp .env.local-EXAMPLE .env.local

# 3. Execute as migrations e o seed do banco SQLite
npm run migrate
npm run seed

# 4. Inicie o servidor de desenvolvimento
npm run dev
```
