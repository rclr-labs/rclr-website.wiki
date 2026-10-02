# Arquitetura

SPA em React sem framework de rotas externo, com conteúdo lido do Firestore em runtime e um conjunto de JSONs gerados a partir de markdown como fallback embutido no bundle.

## Fluxo de execução

```
index.html
  └─ src/main.jsx
       └─ src/App.jsx ............... roteamento + tema
            └─ ContentProvider ....... src/context/ContentContext.jsx (Firestore)
                 ├─ Nav, Hero, Manifesto, About, Agora, Speaking,
                 │  Blog, Testimonials, Agenda, Newsletter,
                 │  Contact, Footer
                 ├─ PostPage      (#/post/:slug)
                 ├─ AuthorityPage (#/autoridade)
                 ├─ ProductsPage  (#/produtos)
                 └─ AdminPage     (#/admin)
```

## Roteamento

`src/App.jsx` implementa um hash router próprio:

| Rota | Renderiza |
|---|---|
| `#/` | home completa |
| `#/post/:slug` | `src/pages/PostPage.jsx` |
| `#/autoridade` | `src/pages/AuthorityPage.jsx` — eminência técnica; os números (palestras, países, anos) são derivados de `src/data/talks.json`, não digitados |
| `#/produtos` | `src/pages/ProductsPage.jsx` — catálogo SaaS; a lista vive numa constante no próprio arquivo |
| `#/admin` | `src/pages/AdminPage.jsx` |

Âncoras simples (`#sobre`, `#blog`) não são rotas: `App.jsx` detecta hash que não começa com `/` e faz `scrollIntoView` depois do render — é o que faz os links do Nav funcionarem a partir de `#/autoridade` e `#/produtos`.

No boot há um caso especial: se `window.location.pathname === '/admin'`, a rota é forçada para `#/admin` — necessário porque o host faz fallback de SPA e o path chega sem hash.

> A seção **Book** (`#livros`, pré-venda do livro) foi removida do site em 02/out/2026 — o componente e o link do Nav saíram. O `content/settings/book.yml` continua no repositório, sem consumidor.

## Tema

- `ThemeContext` (exportado de `App.jsx`) guarda `{ light, accent, setLight }`.
- O atributo `data-theme` é aplicado no `<html>` (`dark` por padrão, `light` no toggle) e todas as cores vêm de variáveis CSS em `src/index.css`.
- Acento: `#7CFFB2` no escuro, `#1f7e4a` no claro.

## Internacionalização

`src/i18n.js` usa `i18next` + `i18next-browser-languagedetector` + `react-i18next`. Recursos embutidos no bundle (PT e EN), detecção pelo idioma do browser e toggle `EN`/`PT` no `Nav`.

## Conteúdo em runtime

`src/context/ContentContext.jsx` carrega, em paralelo, seis fontes do Firestore:

- coleções `posts`, `talks`, `topics`, `testimonials`
- documentos `settings/book` e `settings/oculus`

Regras aplicadas na leitura:

- **posts**: só `published` e, se houver `publishAt`, apenas quando a data já passou (agendamento); ordenados por `date` decrescente.
- **talks**, **topics**, **testimonials**: ordenados por `order`.
- Falha de leitura é capturada (`console.warn`) e não derruba a página — os componentes caem nos dados embutidos.

## Fallback embutido

`scripts/build-content.js` roda antes de `dev` e `build` e converte:

| Origem | Destino |
|---|---|
| `content/posts/*.md` | `src/data/posts.json` |
| `content/talks/*.md` | `src/data/talks.json` |
| `content/settings/book.yml` | `src/data/book.json` |
| `content/settings/oculus.yml` | `src/data/oculus.json` |

Frontmatter é lido com `gray-matter`. Os YAML de settings são normalizados (o CMS salvava sem os delimitadores `---`).

## Inicialização do Firebase

`src/firebase.js` exporta `db`, `auth`, `googleProvider` e `ADMIN_EMAILS`. A config web é montada com precedência para as variáveis `VITE_FIREBASE_*` e **fallback público embutido** — ver [Deploy](Deploy) para o motivo.

## Segurança

`firestore.rules`:

- **leitura pública** em `posts`, `talks`, `topics`, `testimonials`, `settings`;
- **escrita apenas** para `rafael@rclr.com.br` e `larissa@rclr.com.br` (e o mesmo par em `ADMIN_EMAILS`, que controla a UI do painel).

O `apiKey` do Firebase é público por definição (vai no bundle do browser); a proteção real vem dessas regras, não do segredo da chave.

## Estrutura de pastas

```
content/          markdown de posts, talks e YAML de settings
public/           favicon, icons, admin.html
scripts/          build-content.js, seed-firestore.mjs
src/components/   seções da home
src/context/      ContentContext
src/data/         JSON gerado (não versionado)
src/pages/        PostPage, AdminPage
oauth-worker/     Worker Cloudflare legado (Decap CMS, descontinuado)
```
