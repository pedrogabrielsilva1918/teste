# Loja Modelo

Site comercial com catálogo, carrinho, envio do pedido por WhatsApp e painel administrativo.
HTML + CSS + JavaScript no navegador, Node.js no servidor, SQLite como banco. **Sem dependências para instalar.**

## Requisitos
Node.js 22.5 ou superior (https://nodejs.org).

## Rodar no seu computador
```
cd loja
npm start
```
Loja: http://localhost:3000 · Painel: http://localhost:3000/admin (usuário `admin`, senha `admin123`, só em modo de teste).

## Personalizar para um cliente
1. Edite `config/site.json`: nome, logotipo (texto ou `logoImage` com um link https), cores, imagem do banner, textos, WhatsApp (com DDI+DDD, só números, ex. `5511999999999`), Instagram, endereço e horário. As mudanças valem ao recarregar a página.
2. Entre em `/admin` e cadastre produtos, fotos, categorias e preços. Pedidos aparecem na aba "Pedidos" (também chegam no WhatsApp).
3. Para cada novo cliente, use uma cópia do projeto com seu próprio `config/site.json`, senha e banco (`data/`).

## Configuração (variáveis de ambiente)
Veja `.env.example`. Em produção (`NODE_ENV=production`) o servidor **não inicia** sem `ADMIN_PASS` e `SECRET`.
- `ADMIN_USER`, `ADMIN_PASS`: login do painel. Use senha forte.
- `SECRET`: texto aleatório longo que assina a sessão. Gere com `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.
- `DATA_DIR`: pasta do banco e das fotos enviadas. Aponte para um disco persistente.

## Publicar na internet
Qualquer hospedagem que rode Node.js 22+ serve (Render, Railway, Fly.io, VPS).
1. Envie o projeto para um repositório Git (o `.gitignore` já exclui `data/` e `.env`).
2. Crie um serviço Node apontando para o repositório. Comando de início: `npm start`. Não precisa de build.
3. Configure as variáveis acima no painel da hospedagem.
4. **Importante:** anexe um disco persistente e defina `DATA_DIR` para ele. Sem isso, produtos, fotos e pedidos somem a cada novo deploy.
5. Ative HTTPS (as hospedagens acima já fazem isso) e aponte seu domínio.
Em VPS: `NODE_ENV=production ... node server.js` sob `pm2` ou `systemd`, com Nginx ou Caddy como proxy HTTPS.

## Segurança incluída
Senha só no servidor, sessão assinada em cookie HttpOnly/SameSite, limite de tentativas de login, validação de entradas, preços recalculados no servidor (o cliente não consegue alterar valores), consultas SQL parametrizadas, escape de HTML, cabeçalhos de segurança e upload restrito a PNG/JPG/WEBP até 3 MB.
Recomendado: trocar a senha periodicamente e fazer backup da pasta `DATA_DIR`.

## Estrutura
`server.js` (API, banco, login, arquivos) · `config/site.json` (identidade do cliente) · `public/` (site e painel) · `data/` (banco e fotos).
