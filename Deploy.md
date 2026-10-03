# Deploy

O site é publicado em **dois lugares diferentes**, a partir da mesma branch `main`. Só o Cloudflare serve o domínio público.

| Alvo | URL | Como é publicado | Estado |
|---|---|---|---|
| Cloudflare Workers | https://www.rclr.com.br | **deploy manual**: `npm run deploy` deste repositório | **produção (canônico)** |
| Firebase Hosting | https://rclr-website.web.app | deploy manual (`firebase deploy`) | espelho, funcionando |
| Apex `rclr.com.br` | https://rclr.com.br | Worker **`rclr-apex-redirect`** (só 301) | **301 → `www`** — canônico é o `www` |

## Cloudflare Workers (produção)

Configuração em `wrangler.jsonc` (adicionada pelo bot de autoconfiguração em 25/mai/2026):

```jsonc
{
  "name": "rclr-website",
  "compatibility_date": "2026-05-25",
  "assets": { "not_found_handling": "single-page-application" },
  "compatibility_flags": ["nodejs_compat"]
}
```

O `not_found_handling: single-page-application` é o que faz qualquer path cair no `index.html` — é por isso que `#/post/:slug`, `#/admin`, `#/autoridade` e `#/produtos` funcionam com hash router.

> **Workers Builds não está conectado ao repositório.** O merge do PR #1 (02/out/2026) não disparou deploy nenhum — o Worker só muda com `npm run deploy` na máquina de quem publica. Foi por isso que a página em branco de maio sobreviveu até outubro: ver [Postmortem](Postmortem-2026-10-02-pagina-em-branco).

Scripts correspondentes em `package.json`:

```sh
npm run preview   # build + wrangler dev (testa o Worker local)
npm run deploy    # build + wrangler deploy
```

## Firebase Hosting (espelho)

`firebase.json` aponta `public: dist` e reescreve `**` → `/index.html`. O `.firebaserc` está **vazio** (`"projects": {}`), então o primeiro passo é vincular:

```sh
firebase use rclr-website
firebase deploy --only hosting
```

Última publicação verificada: **25/mai/2026 07:44 UTC** (etag do `index.html` bate com o build local). Consequência: o espelho serve um build **anterior** às páginas `#/autoridade` e `#/produtos` até alguém rodar `firebase login --reauth` e publicar de novo.

## Variáveis de ambiente

Seis variáveis, todas de build-time (`import.meta.env`), em `.env.local` (não versionado):

```
VITE_FIREBASE_API_KEY
VITE_FIREBASE_AUTH_DOMAIN
VITE_FIREBASE_PROJECT_ID
VITE_FIREBASE_STORAGE_BUCKET
VITE_FIREBASE_MESSAGING_SENDER_ID
VITE_FIREBASE_APP_ID
```

> **Atenção:** o `.gitignore` (alterado pelo autoconfig do Cloudflare) ignora `.env*`. Um build que não receba essas variáveis **em nenhum outro canal** gera bundle inválido — foi exatamente a causa da página em branco de 02/out/2026. O `src/firebase.js` hoje tem fallback público embutido, então esse build funciona mesmo sem as variáveis.

Recomendado ainda assim configurar no dashboard do Cloudflare: **Workers & Pages → rclr-website → Settings → Build → Variables and Secrets**.

## CI

`.github/workflows/ci.yml` roda `npm ci` + `npm run build` em push e PR para `main` e `develop`. **O CI não publica nada** — é só validação de build.

## Checklist pós-deploy

1. Abrir https://www.rclr.com.br e conferir que o hero ("Built-in quality é uma decisão cultural") aparece — página em branco significa bundle sem config.
2. Abrir a rota `#/admin` e fazer login com uma das contas admin.
3. Conferir no console do browser que não há `auth/invalid-api-key`.
4. Conferir o hash do bundle servido: `curl -s https://www.rclr.com.br/ | grep -o 'index-[A-Za-z0-9_-]*\.js'`.

## Domínios autorizados no Firebase Auth

Testado em 02/out/2026 via `identitytoolkit.accounts:createAuthUri`: `www.rclr.com.br`, `rclr-website.web.app` e `localhost:5173` estão autorizados. Sem isso o login Google falharia com `auth/unauthorized-domain`.

## Redirect do apex

`rclr.com.br` não serve o site: responde **301** para `www.rclr.com.br`, preservando path e query. Quem faz isso é um Worker separado, em `apex-redirect/`:

```sh
cd apex-redirect && wrangler deploy --config wrangler.toml
```

Ele fica separado do Worker do site de propósito — o site segue sendo um deployment só de assets estáticos, sem lógica no caminho crítico. O custom domain `rclr.com.br` pertence a `rclr-apex-redirect`; `www.rclr.com.br` pertence a `rclr-website`. Como o deploy do Worker **não** gerencia o custom domain, mover o domínio é uma operação de API à parte (`PUT /accounts/{id}/workers/domains`, ou o painel).

O `index.html` também declara `<link rel="canonical" href="https://www.rclr.com.br/">`.

## Legado

`oauth-worker/` é um Worker Cloudflare criado para o fluxo OAuth do Decap CMS, removido em 24/mai/2026 e substituído pelo painel em Firestore. Está no repositório mas **fora do fluxo atual**.
