# Postmortem — página em branco (02/out/2026)

**Severidade:** alta (domínio público fora do ar)
**Status:** resolvido e verificado em produção em 02/out/2026

## Sintoma

- `https://www.rclr.com.br` respondia **HTTP 200** mas renderizava só o fundo escuro com a grade — `<div id="root">` sem nenhum filho.
- Console do browser: `Uncaught FirebaseError: Firebase: Error (auth/invalid-api-key).`, originado no bundle servido.
- `https://rclr-website.web.app` (Firebase Hosting) renderizava normalmente — ou seja, o problema era o **bundle publicado no Cloudflare**, não o código da página.

## Diagnóstico

Comparação dos bundles:

| Bundle | Ocorrências de `AIza` / `projectId` / `firebaseapp.com` |
|---|---|
| bundle servido pelo Cloudflare | 0 |
| `rclr-website.web.app/assets/index-Bd-L_WkK.js` | presentes |
| build local com `.env.local` | presentes |

O `src/firebase.js` chamava `getAuth(app)` **no escopo do módulo**. Sem `apiKey`, o `getAuth` lança `auth/invalid-api-key` durante a avaliação do módulo de entrada — o React nunca chega a montar e a página fica em branco, sem nenhuma mensagem visível.

## Causa raiz

Build do Cloudflare Workers executado **sem as variáveis `VITE_FIREBASE_*`**. Agravantes:

- o `.gitignore` adicionado pelo próprio autoconfig do Cloudflare ignora `.env*`, então nenhum arquivo de ambiente vai para um build feito fora da máquina do desenvolvedor;
- o CI (`.github/workflows/ci.yml`) só valida o build — não publica nem checa variáveis;
- o código assumia que as variáveis sempre existiriam (`import.meta.env.X` sem fallback), e a falha é **silenciosa no HTML** (200 + página vazia).

## Linha do tempo

| Quando (UTC) | O que aconteceu |
|---|---|
| 2026-05-18 00:19 | último deploy anterior do Worker `rclr-website` — **é aqui que o bundle sem config entra no ar** |
| 2026-05-25 07:44 | build bom publicado no Firebase Hosting (o espelho nunca quebrou) |
| 2026-05-25 07:45 | bot `cloudflare-workers-and-pages[bot]` abre o PR #1 "Add Cloudflare Workers configuration" |
| 2026-10-02 22:36 | PR #1 mergeado em `main` (`28458c2`) |
| 2026-10-02 ~22:50 | detecção: domínio público em branco, bundle sem config |
| 2026-10-02 ~23:05 | correção `a160046` publicada em `main` |
| 2026-10-02 ~23:20 | `npm run deploy` publica o build corrigido no Worker (version `5030285c`) e o site volta |

> **Correção de hipótese:** a primeira análise supôs que o merge do PR #1 (02/out) teria disparado o build quebrado. O histórico de deployments do Worker mostra que o último deploy antes da correção foi **18/mai** — a página estava em branco desde meados de maio, e o merge de outubro **não** disparou deploy nenhum (Workers Builds não está conectado ao repositório; o deploy é manual).

## Correção aplicada

`src/firebase.js` passou a ter a config web pública como **fallback**, com as variáveis de ambiente mantendo precedência (commit `a160046`, em `main`), seguido de `npm run deploy`.

Por que é seguro: a config web do Firebase é pública por definição — ela sempre foi entregue dentro do bundle do browser. A proteção real está em `firestore.rules` (leitura pública, escrita só para os dois e-mails admin) e nos domínios autorizados do Firebase Auth. O `apiKey` não é um segredo; não confundir com credencial de servidor.

## Verificação em produção (02/out/2026)

| Rota | Resultado |
|---|---|
| `https://www.rclr.com.br/` | renderiza (5.567 caracteres de DOM, sem erro de Firebase) |
| `https://www.rclr.com.br/#/autoridade` | renderiza |
| `https://www.rclr.com.br/#/produtos` | renderiza |
| `/rota-inexistente` | HTTP 200 com o `index.html` (fallback de SPA funcionando) |

## Prevenção

1. **Defesa em profundidade:** configurar `VITE_FIREBASE_*` em *Workers & Pages → rclr-website → Settings → Build → Variables and Secrets*.
2. **Smoke test pós-deploy:** hero renderiza? console limpo? — automatizável com Playwright + `chrome-headless-shell`.
3. **Guard no CI:** falhar o build se o bundle não contiver o `projectId` esperado.
4. ~~**DNS:** publicar o registro do apex `rclr.com.br`.~~ **Feito em 02/out/2026** — o apex é custom domain do mesmo Worker (`PUT /accounts/{id}/workers/domains`; o `POST` equivalente recusa token OAuth com 405).
5. **Espelho:** `rclr-website.web.app` continua no build antigo — precisa de `firebase login --reauth` + `firebase deploy --only hosting`.
