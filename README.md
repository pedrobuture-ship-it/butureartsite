# ButureArt, o site

Página do [ButureArt](https://github.com/pedrobuture-ship-it/butureart-qt), o estúdio 2D de animação quadro a quadro para mesa digitalizadora no Linux. É uma página estática (HTML, CSS e um pouco de JS, sem build), no mesmo estilo do site do ButureBlocks, com o amarelo fosco do app. Português e inglês, com troca pelo botão EN/PT.

```
index.html  styles.css  app.js  i18n-en.js  _headers
assets/     logo.svg (o tatu-bola), foto, QR do Pix, fonte Inter, capturas (webp) e og.jpg
```

## Ver localmente
```bash
python3 -m http.server 8080   # http://localhost:8080
```

## Textos
O português fica no próprio `index.html`; o inglês, em `i18n-en.js` (chave = `data-i18n` / `data-i18n-alt`). Ao mudar um texto, mude os dois.

## Capturas
Saem do próprio app, no repositório [butureart-qt](https://github.com/pedrobuture-ship-it/butureart-qt):

```bash
BUTUREART_SHOTS=/tmp/shots QT_QPA_PLATFORM=offscreen ./build/butureart_tests siteShots   # 1600×1000, com o tatu de docs/art/tatu.png
magick /tmp/shots/editor.png -quality 88 assets/shots/editor.webp                         # e as demais
```
Se o visual do app mudar, refaça as capturas e copie para `assets/shots/`.

## Publicar
É só servir esta pasta (Cloudflare Pages/Workers, GitHub Pages, Netlify…). O arquivo `_headers` já traz o cache e os cabeçalhos de segurança no formato do Cloudflare e do Netlify. Ainda não está publicado em nenhum endereço.

## Licença
Código (HTML, CSS, JS): PolyForm Noncommercial 1.0.0 (`LICENSE` e `NOTICE`). Textos, imagens e foto: CC BY-NC 4.0 (`LICENSE-CONTEUDO`). A fonte Inter é SIL OFL 1.1 (`assets/fonts/Inter-OFL.txt`).

## Apoie o projeto
Chave Pix (aleatória): `853777c5-b781-47fc-97b7-9238093c640f`.
