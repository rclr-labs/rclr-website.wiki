# RCLR Website

Site institucional de **Rafael Navarro Cintra** e **Larissa Rosochansky**: portfólio de palestras, artigos, livro e contato — bilíngue PT/EN.

| | |
|---|---|
| **Repositório** | [rclr-labs/rclr-website](https://github.com/rclr-labs/rclr-website) |
| **Produção** | https://www.rclr.com.br (Cloudflare Workers) |
| **Espelho** | https://rclr-website.web.app (Firebase Hosting) |
| **Stack** | React 19 · Vite 8 · Tailwind 3 · i18next · Firebase (Auth + Firestore) · Cloudflare Workers |
| **Estado** | estável — último commit de código: 25/mai/2026 |
| **Última revisão desta doc** | 02/out/2026 |

## O que o site tem

Uma página única em estética de terminal/CLI, com seções ancoradas:

`Hero` → `Manifesto` → `About` (duas biografias) → `Agora` (now) → `Speaking` (palestras com filtros) → `Book` (pré-venda) → `Blog` → `Testimonials` → `Agenda` → `Newsletter` → `Contato` → `Footer`.

Fora da home há três rotas: artigo (`#/post/:slug`) e painel de administração (`#/admin`).

## Números do conteúdo em produção

| Métrica | Valor | Fonte |
|---|---|---|
| Palestras cadastradas | 17 arquivos / 6 exibidas no filtro "Todas" | `content/talks/*.md` |
| Posts no repositório | 2 (PT + EN) | `content/posts/*.md` |
| Seções na home | 12 | `src/App.jsx` |

## Por onde começar

- Quer entender o código? → **Arquitetura**
- Quer publicar ou mexer no conteúdo? → **Conteúdo e CMS**
- Quer fazer deploy? → **Deploy**
- Caiu a página em branco? → **Postmortem — página em branco (02/out/2026)**

## Comandos essenciais

```sh
npm install            # dependências
npm run dev            # dev server (gera src/data/*.json + vite)
npm run build          # build de produção
npm run deploy         # build + wrangler deploy (Cloudflare)
firebase deploy --only hosting   # espelho no Firebase Hosting
```
