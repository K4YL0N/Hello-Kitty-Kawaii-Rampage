# Lion Horizon

Jogo web Lion Horizon, preparado para publicação no GitHub Pages.

## Estrutura

- `index.html` — página principal e jogo.
- `assets/images/` — imagens locais (quando necessárias).
- `assets/audio/` — áudios locais (quando necessários).
- `assets/fonts/` — fontes locais (quando necessárias).
- `.github/workflows/pages.yml` — publicação automática no GitHub Pages.

## Publicar

1. Extraia este ZIP.
2. Abra seu repositório `Lion-Horizon` no GitHub.
3. Use **Add file → Upload files**.
4. Envie todos os arquivos e pastas desta estrutura, incluindo a pasta oculta `.github`.
5. Confirme em **Commit changes**.
6. Abra **Settings → Pages** e confira se a fonte está configurada como **GitHub Actions**.

Depois do primeiro envio, o workflow publica o site automaticamente a cada atualização da branch principal.

## Dependências externas

O HTML atual carrega Three.js r128 pelo cdnjs e a fonte Saira pelo Google Fonts. É necessária conexão com a internet para carregar esses recursos externos.
