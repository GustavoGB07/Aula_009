# Aula 09: texto, display e sombras

**Nome:** Gustavo
**Disciplina:** Tecnologias Web

## Observações dos passos

**Passo 2. Por que a primeira abreviação removeu o itálico?**
A propriedade `font` redefine para o valor inicial tudo o que é omitido. Como estilo e peso não foram informados, voltaram para `normal`.

**Passo 6. `white-space` x `overflow-wrap`**
`white-space: pre-wrap` preserva os espaços e as quebras escritos no código-fonte. `overflow-wrap: anywhere` permite quebrar uma sequência sem espaços para ela caber na caixa, sem remover caracteres.

**Passo 9. `display: none` x `visibility: hidden`**
Para retirar a amostra do fluxo, uso `display: none`. Para escondê-la mantendo o espaço, uso `visibility: hidden`.

## Perguntas finais

**1. O que `.resumo` herda?**
Herda de `body` a família `Arial, Helvetica, sans-serif`, o tamanho `1rem` (16px no padrão do navegador) e o fator `line-height: 1.6`, que resulta em 25,6px. Já `.apresentacao` tem tamanho próprio de `1.125rem` (18px), então sua altura de linha é 18 × 1,6 = 28,8px.

**2. Por que `font` pode remover um itálico anterior?**
Porque é uma abreviação: as subpropriedades omitidas, incluindo `font-style`, voltam ao valor inicial e sobrescrevem a declaração anterior.

**3. Diferença entre as três propriedades**
- `white-space` controla espaços e quebras de linha (amostra `.mensagem-pre`).
- `overflow-wrap` permite quebrar sequências longas (amostra `.codigo-longo`).
- `text-overflow` define como sinalizar o texto cortado (amostra `.titulo-curto`, junto com `overflow: hidden` e `nowrap`).

**4. `inline`, `block` e `inline-block`**
Com `inline`, os `span` ficam na mesma linha e ignoram `width` e `height`. Com `block`, cada um ocupa uma nova linha e respeita as dimensões. Com `inline-block`, respeitam as dimensões e podem dividir a linha.
`display: none` retira a caixa e seu espaço. `visibility: hidden` deixa a caixa invisível, mas o espaço continua reservado.

**5. Sombra escolhida para os cartões**
`box-shadow: 0 4px 12px 0 rgb(23 40 59 / 18%)`: deslocamento horizontal 0, vertical 4px, desfoque 12px, propagação 0 e cor azul-escura com 18% de opacidade.
A sombra não substitui a margem porque não ocupa espaço no layout nem afasta os cartões. Também não substitui o foco, porque não indica qual elemento está selecionado pelo teclado.

## Desafios

1. Usei só `font-weight: 700`, então não precisei reescrever `font`: tamanho, itálico e altura de linha continuam valendo.
2. Apliquei `uppercase` e `letter-spacing: .05em` somente em `.selo`.
3. O primeiro cartão recebeu uma sombra azulada e um pouco maior.
4. O título da amostra usa reticências porque o texto integral está disponível em `details`. O código longo quebra a linha porque precisa ser lido por inteiro, sem cortes.
