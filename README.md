# Presentes · Ana & Ivan

Página única do Pix dos noivos, feita para ficar no botão de presentes do convite.
Estética puxada do convite impresso: verde-folhagem, rosas vinho, dourado e creme.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Página inteira: HTML, CSS e JavaScript, sem build e sem framework |
| `foto-casal.jpg` | Foto do cabeçalho, 900×1093, comprimida |
| `qrcode-pix.png` | QR Code estático do Pix, sem valor, gerado do Copia e Cola |
| `ornamento-rosa.webp` | Rosa recortada do convite impresso, usada no fundo |
| `cotas/NN.webp` | Foto de cada cota, 480×480, uma por número da lista |

## As 50 cotas

A lista fica no array `COTAS` dentro do `index.html`: `{ i: número, v: valor, t: título, s: complemento }`.

- `v` é o valor sugerido em reais. Hoje todas têm valor: de R$ 13 a R$ 900, somando R$ 8.655 se alguém levasse a lista inteira. `v: 0` desliga o valor e volta o modo "a pessoa digita".
- A lista está ordenada do mais barato ao mais caro. `i` é o número da cota original e é ele que liga o card à foto `cotas/NN.webp` — reordenar a lista não troca as imagens.
- A foto de cada cota é `cotas/NN.webp`, com dois dígitos.
- `COM_FOTO` lista quais números já têm arquivo. Cota sem foto mostra o monograma A & I e não quebra a página.

Para adicionar fotos: jogue as imagens em `assets/cotas-bruto/` (nome começa com o número da cota, ex.: `07.jpg`) e rode

```
python3 scripts/preparar-cotas.py
```

O script recorta em quadrado, reduz para 480×480, converte para webp, salva em `site/cotas/` e atualiza a lista `COM_FOTO`.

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

## Publicação

GitHub Pages, branch `main`, pasta raiz.
