# Hack The Growth — Landing Page

Landing page de materiais da 3ADS, com captura de leads por PHP, envio por e-mail, backup em CSV e integração opcional com Google Sheets via Apps Script.

## Deploy pelo cPanel

O arquivo `.cpanel.yml` publica a aplicação em:

```text
/home1/carlo589/htg.3ads.com.br
```

No cPanel, clone este repositório em uma pasta separada, por exemplo:

```text
/home1/carlo589/repositories/hack-the-growth
```

Depois use **Git Version Control → Manage → Pull or Deploy → Update from Remote → Deploy HEAD Commit**.

O deploy também instala `redirect/.htaccess` no document root de `hackthegrowth.3ads.com.br`, para redirecionar o domínio antigo ao endereço `https://htg.3ads.com.br/`. O registro DNS do domínio antigo precisa apontar para o servidor cPanel para que esse redirecionamento funcione.

O guia de ChatGPT v2 usa um nome de arquivo novo para evitar que o cache de PDFs entregue a versão antiga. A URL anterior recebe um redirecionamento para a v2.

## Configuração privada do Apps Script

Copie `lead-config.example.php` para:

```text
/home1/carlo589/secure/lead-config.php
```

Preencha a URL `/exec` e a mesma chave configurada em `google-sheets-webhook.example.gs`. O arquivo real de configuração não pode ser enviado ao GitHub nem colocado na pasta pública.
