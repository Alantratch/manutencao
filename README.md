# Página institucional de manutenção — Turvo/PR

Página estática sem JavaScript, fontes externas, bibliotecas ou banco de dados.

## Identidade visual

A marca em `public/assets/logo-turvo.png` é uma cópia do original `Logos/Horizontal Cores .png` do bucket R2 `turvodrive` (Cloudflare). É servida no próprio deploy para não depender da disponibilidade do R2 ou do portal principal. O arquivo original não foi alterado.

- Azul institucional: #082d53; verde institucional: #00875a.
- Fundo branco, tipografia de sistema, hierarquia editorial, espaçamento amplo e texto direto. Sem cartões, sombras, gradientes, animação ou elementos decorativos redundantes.
- Referências de design: [UI/UX Pro Max — guia de regras](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/src/ui-ux-pro-max/templates/base/quick-reference.md) e [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/design-principles/).
- Layout fluido, navegação por teclado, texto alternativo da marca, foco visível e área de interação mínima de 44px. Não há promessa de horário de retorno.

## Publicação

Conecte o repositório ao Netlify (branch `main`, diretório `public`, sem comando de build). Em Domain management, adicione `manutencao.turvo.pr.gov.br` e siga as instruções de verificação de domínio. No Cloudflare, configure o CNAME solicitado pelo Netlify em modo DNS only para provisionar HTTPS.

## Uso

A página é genérica e não ativa manutenção nos sistemas municipais. Em um proxy/Worker de manutenção, devolva o HTML com HTTP 503 e `Cache-Control: no-store` apenas quando o modo manutenção estiver habilitado. Sirva também `/assets/logo-turvo.png` a partir do mesmo deploy ou incorpore a imagem no HTML e adapte a CSP; não deixe a URL relativa resolver no sistema indisponível. Não redirecione requisições de API nem exponha dados ou parâmetros originais. O endereço independente da página pode responder HTTP 200. Não encaminhe automaticamente usuários para sistemas que possam estar fora do ar.

## Edição

Edite `public/index.html` e publique na branch principal. Não informe uma previsão de retorno sem confirmação.
