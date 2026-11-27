# Brasa — Chat com IA (PWA)

App de chat com IA que roda no navegador e pode ser instalado no Android como aplicativo.

## Arquivos
- `index.html` — o app (chat, histórico, markdown)
- `manifest.json` — nome, ícone e cores para instalar
- `sw.js` — funciona offline
- `icon-192.png` e `icon-512.png` — ícones

## Ativar o GitHub Pages
1. No repositório, abra **Settings > Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Selecione a branch **main** e a pasta **/ (root)** e toque em **Save**.
4. Espere 1–2 minutos. O link aparece no topo da página: `https://SEU-USUARIO.github.io/NOME-DO-REPO/`

## Instalar no celular
1. Abra o link no **Chrome**.
2. Toque nos **3 pontinhos > Instalar app** (ou "Adicionar à tela inicial").

## Conectar sua IA
No `index.html`, edite a função `enviarParaIA(mensagem, historico)`. Ela precisa devolver o texto da resposta.

## Atualizar o app
Depois de editar arquivos, troque `brasa-v1` para `brasa-v2` no `sw.js` e feche/abra o app.

## Trocar o nome
Troque "Brasa" em `index.html` (`<title>` e `APP_NOME`) e em `manifest.json`.
