# Postmortem — página em branco (02/out/2026)

**Severidade:** alta (domínio público fora do ar)
**Status:** corrigido no código (`a160046`); deploy do Cloudflare em verificação

## Sintoma

- `https://www.rclr.com.br` respondia **HTTP 200** mas renderizava só o fundo escuro com a grade — `<div id="root">` sem nenhum filho.
- Console do browser: `Uncaught FirebaseError: Firebase: Error (auth/invalid-api-key).`, originado em `/assets/index-usAtSGcg.js`.
- `https://rclr-website.web.app` (Firebase Hosting) renderizava normalmente — ou seja, o problema era o **bundle publicado no Cloudflare**, não o código da página.

## Diagnóstico

Comparação dos bundles:

| Bundle | Ocorrências de `AIza` / `projectId` / `firebaseapp.com` |
|---|---|
| `www.rclr.com.br/assets/index-usAtSGcg.js` | 0 |
| `rclr-website.web.app/assets/index-Bd-L_WkK.js` | presentes |
| build local com `.env.local` | presentes |

O `src/firebase.js` chama `getAuth(app)` **no escopo do módulo**. Sem `apiKey`, o `getAuth` lança `auth/invalid-api-key` durante a avaliação do módulo de entrada — o React nunca chega a montar e a página fica em branco, sem nenhuma mensagem visível.

## Causa raiz

Build do Cloudflare Workers executado **sem as variáveis `VITE_FIREBASE_*`**. Agravantes:

- o `.gitignore` adicionado pelo próprio autoconfig do Cloudflare ignora `.env*`, então nenhum arquivo de ambiente vai para o build da plataforma;
- o CI (`.github/workflows/ci.yml`) só valida o build — não publica nem checa variáveis;
- o código assumia que as variáveis sempre existiriam (`import.meta.env.X` sem fallback), e a falha é **silenciosa no HTML** (200 + página vazia).

## Linha do tempo

| Quando (UTC) | O que aconteceu |
|---|---|
| 25/mai/2026 07:44 | build bom publicado no Firebase Hosting |
| 25/mai/2026 07:45 | bot `cloudflare-workers-and-pages[bot]` abre o PR #1 "Add Cloudflare Workers configuration" |
| 02/out/2026 22:36 | PR #1 mergeado em `main` (`28458c2`) — passa a existir `wrangler.jsonc` + plugin do Cloudflare |
| 02/out/2026 ~22:50 | detecção: domínio público em branco, bundle sem config |
| 02/out/2026 ~23:05 | correção `a160046` publicada em `main` |

> **Incerteza marcada:** não há log de quando `index-usAtSGcg.js` foi publicado. O PR ficou aberto de maio a outubro, então a quebra pode ter começado antes do merge. O merge é o gatilho mais provável, **não confirmado**.

## Correção aplicada

`src/firebase.js` passou a ter a config web pública como **fallback**, com as variáveis de ambiente mantendo precedência (commit `a160046`, em `main`).

Por que é seguro: a config web do Firebase é pública por definição — ela sempre foi entregue dentro do bundle do browser. A proteção real está em `firestore.rules` (leitura pública, escrita só para os dois e-mails admin) e nos domínios autorizados do Firebase Auth. O `apiKey` não é um segredo; não confundir com credencial de servidor.

## Prevenção

1. **Defesa em profundidade:** configurar `VITE_FIREBASE_*` em *Workers & Pages → rclr-website → Settings → Build → Variables and Secrets*.
2. **Smoke test pós-deploy:** hero renderiza? console limpo? — automatizável com Playwright + `chrome-headless-shell`.
3. **Guard no CI:** falhar o build se o bundle não contiver o `projectId` esperado.
4. **DNS:** publicar o registro do apex `rclr.com.br` (hoje só `www` resolve).
