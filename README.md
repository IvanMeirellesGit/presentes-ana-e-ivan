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

A lista fica no array `COTAS` dentro do `index.html`: `{ i: número, t: título, s: complemento, v: valor }`.

- `v` é o valor sugerido em reais. Hoje todas estão em `0`, que significa **sem valor** — a pessoa digita no app do banco.
- A foto de cada cota é `cotas/NN.webp`, com dois dígitos.
- `COM_FOTO` lista quais números já têm arquivo. Cota sem foto mostra o monograma A & I e não quebra a página.

Para adicionar fotos: jogue as imagens em `assets/cotas-bruto/` (nome começa com o número da cota, ex.: `07.jpg`) e rode

```
python3 scripts/preparar-cotas.py
```

O script recorta em quadrado, reduz para 480×480, converte para webp, salva em `site/cotas/` e atualiza a lista `COM_FOTO`.

## Como o Pix funciona aqui

- O botão principal, o QR Code, a cota "valor solto" e o carrinho copiam o código Copia e Cola **sem valor**. O app do banco pede quanto a pessoa quer mandar.
- O carrinho serve para juntar quantas cotas a pessoa quiser: não há limite, nada esgota e várias pessoas podem escolher a mesma cota. Ele guarda a seleção em `localStorage` (chave `presentes-ana-ivan-carrinho`), então sobrevive a recarregar.
- Se um dia as cotas ganharem valor (`v` maior que zero), o carrinho soma e gera um Pix único com o total, com o campo `54` e o CRC recalculado. Com todas sem valor, ele copia o código sem valor.
- Recebedor: **IVAN ROBERTO MEIRELLES** · Inter · `ivanmeirellespix@gmail.com`

## Editar

No topo do `<script>`:

- `CHAVE`: a chave Pix exibida como texto
- `CONVITE_URL`: link de volta para o convite ou formulário de presença. Vazio esconde o link.
- `PIX_BASE`: o código Copia e Cola do banco. Trocou de chave? Gere um código novo no app e substitua aqui.

## Publicação

GitHub Pages, branch `main`, pasta raiz.
