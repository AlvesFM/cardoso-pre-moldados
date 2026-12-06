# Cardoso Pré-Moldados — site

Site institucional de uma página da Cardoso Pré-Moldados (Park Way, Brasília - DF).

- `index.html`: página completa (HTML, CSS e JS no mesmo arquivo, sem build).
- `imagens/`: fotos em WebP otimizadas, `favicon.svg` e `og-cardoso.jpg` (prévia ao compartilhar o link).
- `robots.txt` e `sitemap.xml`: SEO básico.

Publicado na Vercel a partir da branch `main`.

- `privacidade/`: política de privacidade (LGPD). O aviso de cookies grava a escolha em `localStorage` (`cookies-cardoso`) e libera o Google Ads pelo Consent Mode só se o visitante aceitar.
- `obrigado/`: página que registra a conversão do Google Ads antes de abrir o WhatsApp. Conta no máximo uma conversão a cada 30 min por navegador.
- Imagens do catálogo e da galeria têm versões `-480` e `-800` usadas via `srcset`. Ao trocar uma foto, gere também essas versões.

## Restaurar a versão anterior às correções da auditoria (dez/2026)

A versão de antes está marcada com a tag `backup/antes-auditoria-2026-12-06`. Cada correção é um commit separado, então dá para desfazer só uma parte com `git revert <commit>`. Para voltar tudo:

```sh
git switch main
git revert --no-edit backup/antes-auditoria-2026-12-06..HEAD   # desfaz as correções com novos commits
# ou, para só ver a versão antiga: git switch --detach backup/antes-auditoria-2026-12-06
```

## Fotos

As fotos de produtos e do pátio são da própria Cardoso Pré-Moldados, enviadas pelo cliente, e foram tratadas (cor, contraste, nitidez e enquadramento) sem alterar os produtos:

- `capa`: foto de blocos de concreto enfileirados ao fundo da capa, enviada pelo cliente. Ampliada com Real-ESRGAN e misturada com a original para manter a textura real, com ruído de cor removido. Tem recorte próprio para celular (`-mobile`). Os blocos não foram redesenhados.
- `catalogo-*`: fotos oficiais enviadas pelo cliente (bloco, canaleta e bloquete de 16 faces; o cobogó continua sendo o recorte da foto do pátio). Todas recortadas e montadas no mesmo fundo de estúdio, com a mesma luz, sombra e enquadramento (1200×900). A canaleta foi ampliada com Real-ESRGAN e misturada com a original para manter a textura. Os produtos não foram redesenhados.
- `foto-*`: fotos do pátio usadas na seção da empresa e na galeria.
- `og-cardoso.jpg`: imagem de compartilhamento montada com os recortes.

Duas fotos da galeria vêm do [Unsplash](https://unsplash.com) (Licença Unsplash: uso comercial gratuito, sem necessidade de atribuição):

| Arquivo | Foto original |
| --- | --- |
| g-maquinas | photo-1647735282077-c12699af40be |
| g-concretagem | photo-1651195297119-afc97f14a40d |

As imagens ficam em `https://images.unsplash.com/<id>`.
