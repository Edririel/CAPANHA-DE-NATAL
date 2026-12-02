# Sorteio de Natal - Bom Dia Supermercado

Site estático (HTML, CSS e JS puros), pronto para o GitHub Pages.

## Publicar no GitHub Pages
1. Crie um repositório novo no GitHub (ex.: `sorteio-natal`), público.
2. Envie todos os arquivos desta pasta para a raiz do repositório
   (no site do GitHub: Add file > Upload files, arraste o conteúdo da pasta e faça o commit).
3. No repositório, vá em Settings > Pages.
4. Em Build and deployment, escolha Source: Deploy from a branch, Branch: `main`, pasta `/ (root)`, e clique em Save.
5. Em 1 a 2 minutos o site fica em `https://SEU-USUARIO.github.io/sorteio-natal/`.

Todos os caminhos são relativos, então funciona em subpasta sem ajuste.

## Rodar localmente
Abra a pasta no VS Code e use a extensão Live Server em `index.html`.

## Estrutura
- `index.html`
- `css/style.css`
- `js/main.js`
- `assets/hotpark.jpg`
- `.nojekyll` (faz o GitHub Pages servir os arquivos como estão)
