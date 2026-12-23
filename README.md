# Site institucional da Larzus Apps

Site estático simples para publicar no GitHub Pages. A página não usa frameworks, fontes externas nem JavaScript de terceiros.

## Publicação pelo GitHub Pages

1. Crie um repositório GitHub para o site institucional.
2. Envie o conteúdo desta pasta para a raiz do repositório, incluindo `index.html` e `CNAME`.
3. Em **Settings → Pages**, selecione a branch publicada e a pasta `/ (root)`.
4. Em **Custom domain**, configure `larzusapps.com` e aguarde a verificação do DNS.
5. Configure os registros DNS para o domínio raiz conforme os endereços atuais mostrados pela documentação do GitHub Pages. Não remova registros de outros subdomínios, como o painel administrativo.
6. Depois que o certificado estiver disponível, ative **Enforce HTTPS**.

O painel pode continuar no Cloudflare em `biblia-admin2.larzusapps.com`, e a API pode continuar no Railway. Os serviços usam nomes de host separados.

## Conteúdo

- `index.html` — página inicial do site.
- `CNAME` — domínio personalizado `larzusapps.com`.

Os links de privacidade e exclusão apontam para as páginas públicas hospedadas no Cloudflare Workers.
