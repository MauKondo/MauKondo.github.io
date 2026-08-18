# maukondo.github.io

Documentos públicos exigidos pelas lojas de aplicativos.

## Overdraw

| Página | URL |
|---|---|
| Política de privacidade | https://maukondo.github.io/overdraw/privacidade/ |
| Exclusão de conta | https://maukondo.github.io/overdraw/exclusao-de-conta/ |

As duas URLs são declaradas no Google Play Console (Data safety e Store
listing). **Se mudarem de endereço, atualize o Console junto** — o Google
verifica se respondem.

## Como isto é servido

HTML puro, sem dependência de build. O arquivo `.nojekyll` desliga o Jekyll de
propósito: uma falha de build deixaria as páginas fora do ar, e elas precisam
responder sempre.

Cada página é autocontida (CSS embutido, nenhum recurso externo), então não há
como quebrar por CDN fora do ar. Respeitam tema claro/escuro do sistema.

## Origem do conteúdo

O texto nasce em `docs/politica-privacidade.md` e `docs/exclusao-de-conta.md`
do repositório do Overdraw, onde ficam junto das decisões que os justificam.
**Ao mudar o que o app coleta, mude os dois lados** — e a declaração de Data
safety no Play Console.
