# Game Planner

Site responsivo e instalável (PWA) para organizar sua biblioteca de jogos e acompanhar quais você concluiu. Não há campo de data prevista.

## Publicar gratuitamente com GitHub Pages
1. Extraia este ZIP.
2. Crie uma conta em https://github.com/ (se ainda não tiver) e crie um repositório público chamado `game-planner`.
3. Envie todos os arquivos e a pasta `icons` para a raiz do repositório.
4. No repositório, abra **Settings → Pages**.
5. Em **Build and deployment**, selecione **Deploy from a branch**, escolha `main` e `/ (root)`, depois **Save**.
6. Aguarde a publicação. Seu endereço ficará parecido com `https://SEU-USUARIO.github.io/game-planner/`.

## Instalar no celular
Abra o endereço publicado no Chrome → menu ⋮ → **Instalar app** ou **Adicionar à tela inicial**.
No computador, use o ícone de instalação que aparece na barra de endereço do Chrome/Edge, quando disponível.

## Armazenamento e sincronização
- Jogos e imagens ficam no IndexedDB do navegador/dispositivo.
- O site funciona offline depois da primeira visita e o PWA pode ser instalado.
- **Não há sincronização automática entre aparelhos** nesta versão. Use Exportar backup em um aparelho e Importar backup no outro.
- Para sincronização em nuvem e login, é necessário configurar um serviço de banco de dados/autenticação (por exemplo, Supabase) com credenciais próprias.

## Limites das imagens
Imagens enviadas do aparelho: até 5 MB por imagem. Links externos dependem de o site da imagem permitir acesso direto.
