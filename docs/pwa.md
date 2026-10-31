# ScanEntrega — Guia de Desenvolvimento do PWA

PWA de captura de campo (estilo Google Lens) em **Vanilla** (HTML, CSS e JS com módulos ES). O celular só captura, valida a luminosidade e envia; o servidor faz o pré-processamento (OpenCV) e o OCR/IA.

Prompts prontos para gerar o app e a publicação:
- [`PWA/prompt-01-aplicacao.md`](PWA/prompt-01-aplicacao.md)
- [`PWA/prompt-02-publicacao.md`](PWA/prompt-02-publicacao.md)

## 1. Stack

| Camada | Escolha |
|--------|---------|
| Front-end | HTML, CSS e JavaScript puros (módulos ES) |
| Fila offline | Dexie.js (IndexedDB), servido localmente em `vendor/` |
| Cache/offline | Service Worker próprio (app shell) |
| Servidor | API própria (multipart) com OpenCV + OCR/IA |
| Autenticação | JWT em `Authorization: Bearer` |

## 2. Requisitos

- **HTTPS** obrigatório (câmera, Service Worker e instalação); `localhost` é exceção.
- Manifest válido, Service Worker ativo e ícones 192/512 (inclui maskable).
- API com CORS liberando a origem do PWA (POST/OPTIONS e header `Authorization`).

## 3. Estrutura de arquivos

```
pwa/
├── index.html
├── manifest.json
├── sw.js                  # na raiz, para ter escopo sobre todo o app
├── offline.html
├── css/style.css
├── js/
│   ├── config.js          # API_URL, limites, timeout, getAuthHeaders()
│   ├── app.js             # inicialização, registro do SW, eventos
│   ├── camera.js          # getUserMedia e captura
│   ├── quality.js         # luminosidade
│   ├── db.js              # Dexie e fila
│   ├── sync.js            # envio, retry, lock
│   └── ui.js              # miniaturas, status, online/offline
├── vendor/dexie.min.js    # versão fixa, local (sem CDN)
└── icons/
```

## 4. Fluxo da aplicação

1. **Captura:** câmera traseira (`facingMode: environment`); o frame vai para um `<canvas>` oculto e vira JPEG (qualidade 0.85). Nada é salvo na galeria.
2. **Qualidade:** imagem reduzida (64x64), luminância média `0.299R + 0.587G + 0.114B`. Rejeita se `< 40` (escura) ou `> 220` (estourada).
3. **Fila:** foto aprovada é gravada no IndexedDB (`blob`, `timestamp`, `batchId`, `status`, `tentativas`). Suporta 1 ou N fotos por lote, com limite de fila (ex.: 20).
4. **Envio:** POST `multipart/form-data` (campo `photo`), uma foto por vez, com timeout (`AbortController`).
5. **Descarte:** resposta `ok` → registro removido do IndexedDB.
6. **Reenvio:** evento `online` e inicialização disparam a sincronização, com lock contra concorrência.

### Tratamento de respostas

| Resposta | Ação |
|----------|------|
| 2xx | Remove da fila |
| Rede / 5xx | Mantém, incrementa tentativas, backoff exponencial |
| 401 | Pausa e solicita novo token |
| 408 / 429 | Retenta depois |
| Outros 4xx | Marca `erro`, sem loop de retry |

## 5. Manifest

```json
{
  "name": "ScanEntrega - Captura de Campo",
  "short_name": "ScanEntrega",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#ffffff",
  "theme_color": "#0d6efd",
  "lang": "pt-BR",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "icons/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

## 6. Service Worker

- Pré-cache do app shell completo (HTML, offline, manifest, CSS, `js/`, `vendor/dexie.min.js`, ícones) em cache versionado (`scanentrega-v1`).
- Cache-first para estáticos; network-first com fallback para `offline.html` em navegação.
- Limpeza de caches antigos no `activate`.
- **Não** interceptar nem cachear o POST da API.
- Avisar o usuário quando houver nova versão. Background Sync (`sync-fotos`) é opcional, com fallback para `online`.

## 7. Segurança e privacidade

- Nenhum segredo no código; o token JWT vem de login e é lido por `getAuthHeaders()`.
- Não definir `Content-Type` manualmente no multipart (o browser gera o boundary).
- Fotos não ficam no aparelho após envio bem-sucedido.
- CSP restrita e `Permissions-Policy: camera=(self)` na publicação.

## 8. Testes

1. DevTools → **Application**: manifest, SW e Cache Storage.
2. Tirar 3 fotos offline → miniaturas persistem após recarregar.
3. Foto escura/estourada é rejeitada e não entra na fila.
4. Voltar online → 3 fotos enviadas em sequência e removidas do IndexedDB.
5. Falha na 2ª foto → 2ª e 3ª permanecem e são retentadas.
6. Lighthouse (PWA, Performance, Acessibilidade).
7. Dispositivos reais: Chrome Android e Safari iOS (Adicionar à Tela de Início).
8. Local: `npx serve pwa`; no celular, usar túnel HTTPS (localtunnel, Cloudflare Tunnel ou ngrok).

## 9. Publicação

Resumo (detalhes em [`PWA/prompt-02-publicacao.md`](PWA/prompt-02-publicacao.md)):

- Hospedagem estática com HTTPS: GitHub Pages, Netlify, Cloudflare Pages ou Nginx.
- `sw.js` e `index.html` com `Cache-Control: no-cache`; `manifest.json` como `application/manifest+json`.
- A cada release, incrementar a versão do cache do SW.
- Rollback: republicar a versão anterior com número de cache maior.

## 10. Checklist de entrega

- [ ] Estrutura modular e Dexie local
- [ ] Captura em memória, sem galeria
- [ ] Controle de luminosidade (40–220)
- [ ] Fila offline com 1 ou N fotos
- [ ] Envio com retry, timeout e lock
- [ ] Manifest "ScanEntrega" e SW com app shell completo
- [ ] Funciona offline e é instalável em Android e iOS
- [ ] Publicado em HTTPS e aprovado no Lighthouse

## 11. Referências

- https://web.dev/progressive-web-apps/
- https://developer.mozilla.org/pt-BR/docs/Web/Progressive_web_apps
- https://dexie.org/
