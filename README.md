# Presentes · Ana & Ivan

Página única do Pix dos noivos, feita para ficar no botão de presentes do convite.
Estética puxada do convite impresso — verde, creme e vinho —, mas sem a camada de ornamentação de
template: sem fios com rótulo em caixa alta, sem moldura dupla, sem preço em dourado, sem cursiva
em título. A cursiva aparece só nos nomes e na assinatura; o resto é a serifada.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Página inteira: HTML, CSS e JavaScript, sem build e sem framework |
| `foto-casal.jpg` | Foto do cabeçalho, 800×800, exibida em círculo |
| `qrcode-pix.png` | QR Code estático do Pix, sem valor, gerado do Copia e Cola |
| `cotas/NN.webp` | Foto de cada cota, 480×480, uma por número da lista |

## As 50 cotas

A lista fica no array `COTAS` dentro do `index.html`: `{ i: número, v: valor, t: título, s: complemento }`.

- `v` é o valor sugerido em reais. São 51 cotas (a 51ª é a academia), de R$ 50 a R$ 1.000, somando R$ 12.740 se alguém levasse a lista inteira. `v: 0` desliga o valor e volta o modo "a pessoa digita".
- A lista está ordenada do mais barato ao mais caro. `i` é o número da cota original e é ele que liga o card à foto `cotas/NN.webp` — reordenar a lista não troca as imagens.
- A foto de cada cota é `cotas/NN.webp`, com dois dígitos.
- `COM_FOTO` lista quais números já têm arquivo. Cota sem foto mostra o monograma A & I e não quebra a página.

Para adicionar fotos: jogue as imagens em `assets/cotas-bruto/` (nome começa com o número da cota, ex.: `07.jpg`) e rode

```
python3 scripts/preparar-cotas.py
```

O script recorta em quadrado, reduz para 480×480, converte para webp, salva em `site/cotas/` e soma o número à lista `COM_FOTO`.

Para os memes é o mesmo, com outra pasta e outra regra de enquadramento:

```
python3 scripts/preparar-cotas.py --memes
```

Lê de `assets/memes-candidatos/`. Foto de pessoa é recortada para preencher o card; meme é centralizado sobre o creme do card, porque metade dos templates é alta ou larga demais e o recorte cortaria a piada. As 51 cotas têm imagem: 43 são memes e 8 vieram de `assets/cotas-bruto/` (02, 05, 07, 11, 15, 28, 29 e 51).

## Como o Pix funciona aqui

- Cada cota tem valor. Tocar numa cota joga ela no carrinho; tocar de novo aumenta a quantidade.
- O carrinho soma tudo e gera **um único Pix com o total** (campo `54`, CRC recalculado). Três cotas de R$ 50 viram um Pix de R$ 150.
- Não há limite de quantidade e nada esgota: várias pessoas podem escolher a mesma cota, e a mesma pessoa pode repetir.
- O carrinho guarda a seleção em `localStorage` (chave `presentes-ana-ivan-carrinho`), então sobrevive a recarregar.
- O botão do topo, a cota "valor solto" e o QR Code usam o código **sem valor**, para quem prefere digitar o quanto quiser no app.
- Recebedor: **IVAN ROBERTO MEIRELLES** · Inter · `ivanmeirellespix@gmail.com`

## Editar

No topo do `<script>`:

- `CHAVE`: a chave Pix exibida como texto
- `CONVITE_URL`: link de volta para o convite ou formulário de presença. Vazio esconde o link.
- `PIX_BASE`: o código Copia e Cola do banco. Trocou de chave? Gere um código novo no app e substitua aqui.

## Páginas que sobem por bloco

O site é dividido em `<section class="tela">`: capa, Pix e fecho. Com `scroll-snap-type: y proximity`
no `html`, cada uma ocupa a altura da tela (`100svh` menos a barra do carrinho) e o conteúdo é
centralizado — ao rolar, o bloco inteiro sobe, como troca de página.

A lista das 51 cotas **não** é bloco de página: ela tem 7 mil pixels e cabeçaria o gesto. Nela o
scroll é livre, e o snap só acontece no título, para o bloco entrar alinhado.

Atenção em dois pontos: `scroll-snap-type: mandatory` quebra a lista (prende a rolagem no primeiro
ponto) e gestos muito rápidos em sequência podem ser ignorados enquanto o anterior acomoda — por
isso é `proximity`, e não `mandatory`.

## Movimento

Uma personalidade só, suave: `cubic-bezier(.4,0,.2,1)`, em três durações declaradas no `:root`.

| O que | Duração |
|---|---|
| toque no card (hover, press) | 120ms |
| mudança de estado (card entra no carrinho, selo) | 200ms |
| entrada do cabeçalho, painel do carrinho, aviso | 300ms |
| zoom de acomodação da foto do topo | 700ms, uma vez por carregamento |

Não há animação de revelação por rolagem. Fade e slide em toda seção é o que deixa cara de
template genérico e atrapalha a leitura de 51 cards. O que dá vida é a entrada única do
cabeçalho (4 elementos, 55ms entre eles), o selo que pulsa quando a cota entra no carrinho e
o total que pulsa quando muda.

`prefers-reduced-motion: reduce` zera as durações e mantém o estado final — nada fica invisível.

## Publicação

GitHub Pages, branch `main`, pasta raiz.
