# Faggian Leal — Landing page

Landing page estática, responsiva e em português, preparada para GitHub + Cloudflare Pages.

## Arquivos
- `index.html`: conteúdo e estrutura.
- `style.css`: identidade visual azul e branco e adaptação para celular.
- `script.js`: menu mobile e ano automático no rodapé.
- `assets/foto-perfil.jpg`: coloque aqui sua foto.

## Personalizar a foto
1. Escolha uma foto sua, de preferência vertical, bem iluminada e com fundo simples.
2. Renomeie o arquivo para `foto-perfil.jpg`.
3. Coloque-o dentro da pasta `assets`, substituindo a imagem de exemplo (não há foto incluída).
4. A página já está configurada para exibi-la.

## WhatsApp
O número configurado nos links é `5521967415188` (Brasil + DDD 21 + número informado).
Se trocar o número futuramente, substitua as ocorrências em `index.html`.

## Testar localmente
Abra `index.html` no navegador. Para melhor experiência, use uma extensão de servidor local, como Live Server no VS Code.

## Publicar no GitHub
1. Crie um repositório no GitHub.
2. Envie todos os arquivos e pastas deste projeto para a raiz do repositório.
3. Confira se `index.html` está na raiz.

## Publicar na Cloudflare Pages
1. Entre em https://dash.cloudflare.com/ e abra **Workers & Pages**.
2. Selecione **Create application** > **Pages** > **Connect to Git**.
3. Autorize o GitHub e selecione o repositório.
4. Framework preset: **None**.
5. Build command: deixe vazio.
6. Build output directory: `/` (raiz do projeto).
7. Clique em **Save and Deploy**.

A Cloudflare fornecerá um endereço `*.pages.dev`. É possível conectar um domínio próprio depois; o domínio próprio normalmente é pago.

## Observações importantes
- Esta primeira versão não usa banco de dados, login, formulário que armazena dados ou envio automático de e-mails. Os botões encaminham para o WhatsApp.
- Os textos descrevem serviços de forma geral. Antes de divulgar, confirme quais serviços você efetivamente presta, as regras aplicáveis e as localidades em que pode atuar.
- Não prometa prazo, resultado ou disponibilidade sem confirmar cada caso.
- Google Fonts é carregado externamente; sem internet, o navegador usa fontes alternativas.
- Não há rastreador/analytics instalado nesta versão.
