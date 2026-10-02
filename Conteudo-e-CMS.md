# Conteúdo e CMS

Existem **duas fontes de conteúdo**, e é importante não confundi-las:

| Fonte | Onde vive | Quem usa |
|---|---|---|
| Markdown no repositório | `content/**` | build gera `src/data/*.json` (fallback embutido) |
| Firestore | projeto `rclr-website` | **o que aparece em produção** |

Em produção, `ContentContext` lê o Firestore. Se a leitura falhar, a página continua de pé com o conteúdo embutido dos JSONs.

## Painel de administração

- URL: `https://www.rclr.com.br/#/admin` (ou `/admin`, que o app converte no boot).
- Login: Google, restrito a `rafael@rclr.com.br` e `larissa@rclr.com.br`.
- O que gerencia: `posts`, `talks`, `topics`, `testimonials` e os documentos `settings/book` e `settings/oculus`.
- Arquivo: `src/pages/AdminPage.jsx`.

O login usa `signInWithPopup` com fallback para `signInWithRedirect` caso o popup seja bloqueado (commit `5776c19`).

## Markdown (versionado)

### Posts — `content/posts/*.md`

```yaml
---
title: "O que ninguém te conta sobre métricas de qualidade"
date: 2026-05-12
excerpt: "Cobertura de testes não é o KPI que você pensa que é."
lang: pt          # pt | en
published: true
---
corpo em markdown...
```

O `slug` é o nome do arquivo sem `.md`. Só entram posts com `published` diferente de `false`, ordenados por `date` decrescente.

### Talks — `content/talks/*.md`

```yaml
---
order: 0
conference: "SeleniumConf & AppiumConf 2026"
year: "2026"
international: true
speakers: [Rafael, Larissa]
topic_pt: "..."
topic_en: "..."
location_pt: "Valência, Espanha"
location_en: "Valencia, Spain"
description_pt: "..."
description_en: "..."
video_url: ""
slides_url: ""
show_detail: true
---
```

- `order` define a posição na lista (menor primeiro).
- `international: true` gera o badge de internacional.
- `show_detail: true` habilita o "Ver detalhes"/abstract.

### Settings — `content/settings/*.yml`

`oculus.yml` controla a seção do projeto Oculus. Aceita YAML puro ou com delimitadores `---`.

> `book.yml` (pré-venda do livro) segue sendo lido pelo `build-content.js` e gera `src/data/book.json`, mas **nenhum componente consome** desde 02/out/2026, quando a seção Book saiu do site.

## Seed do Firestore

`scripts/seed-firestore.mjs` popula o Firestore via REST a partir de `src/data/*.json`, lendo as credenciais de `.env.local`:

```sh
node scripts/seed-firestore.mjs
```

É o caminho para levar conteúdo do repositório para o Firestore (ou restaurar tudo do zero).

## Agendamento de posts

No Firestore, um post com `published: true` e `publishAt` no futuro **não aparece** até a data passar — o filtro está em `src/context/ContentContext.jsx`.
