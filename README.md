# Shift

PWA pessoal para executar treinos de esteira e escada. Sem backend: tudo roda no navegador e o registro fica no aparelho (localStorage `cardio.sessions`).

## Publicar no GitHub Pages
1. Crie um repositório (ex.: `shift`) e suba todos os arquivos desta pasta na raiz.
2. Em Settings > Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`, e salve.
3. Em 1 a 2 minutos o app fica em `https://SEU-USUARIO.github.io/shift/`.
4. No iPhone, abra o link no Safari > Compartilhar > Adicionar à Tela de Início.

Ao mudar arquivos, troque a versão em `sw.js` (`shift-v3` → `shift-v4`) para o app instalado baixar a versão nova.
