# Página institucional de manutenção — Turvo/PR

Página estática, sem JavaScript, bibliotecas externas ou banco de dados. Logo oficial incorporado no HTML para evitar dependência do portal principal. Identidade visual: azul #082d53, verde #00875a.

## Publicação

Conecte o repositório ao Netlify (branch `main`, diretório `public`, sem comando de build). Em Domain management, adicione `manutencao.turvo.pr.gov.br` e siga as instruções de verificação de domínio. No Cloudflare, configure o CNAME solicitado pelo Netlify em modo DNS only para provisionar HTTPS.

## Uso

A página é genérica e não ativa manutenção nos sistemas municipais. Em um proxy/Worker de manutenção, devolva seu HTML com HTTP 503 e `Cache-Control: no-store` apenas quando o modo manutenção estiver habilitado. Não redirecione requisições de API nem exponha dados ou parâmetros originais. O endereço independente da página pode responder HTTP 200. Não encaminhe automaticamente usuários para sistemas que possam estar fora do ar.

## Edição

Edite `public/index.html` e publique na branch principal. Não informe uma previsão de retorno sem confirmação.
