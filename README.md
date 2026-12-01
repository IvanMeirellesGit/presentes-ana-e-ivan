# Presentes · Ana & Ivan

Página única do Pix dos noivos, feita para ficar no botão de presentes do convite.
Estética puxada do convite impresso: verde-folhagem, rosas vinho, dourado e creme.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Página inteira: HTML, CSS e JavaScript, sem build e sem dependência de framework |
| `foto-casal.jpg` | Foto do cabeçalho, recortada em 900×1093 e comprimida |
| `qrcode-pix.png` | QR Code estático do Pix, sem valor definido, gerado a partir do código Copia e Cola |
| `ornamento-rosa.webp` | Ornamento floral recortado do convite impresso |

## Como o Pix funciona aqui

- O botão principal, o QR Code e a cota **Valor livre** usam o código Copia e Cola original, sem valor. O app do banco pede o valor.
- As cotas não têm limite de quantidade: a mesma cota pode ser escolhida por várias pessoas, e cada pessoa pode repetir a mesma cota quantas vezes quiser.
- Toque numa cota e ela entra no carrinho. O carrinho soma tudo e gera **um único código** com o total (campo `54`, CRC recalculado). Quem quiser dar três cotas de R$ 50 paga um Pix de R$ 150.
- O carrinho fica em `localStorage` (chave `presentes-ana-ivan`), então sobrevive a recarregar a página.
- Recebedor: **IVAN ROBERTO MEIRELLES** · Inter · `ivanmeirellespix@gmail.com`

## Editar

Tudo o que muda com frequência está no topo do `<script>`, dentro de `index.html`:

- `CHAVE`: a chave Pix exibida como texto
- `CONVITE_URL`: link de volta para o convite ou formulário de presença. Vazio esconde o link.
- `PIX_BASE`: o código Copia e Cola do banco. Se trocar de chave, gere um código novo no app e substitua aqui.

As cotas ficam no HTML, em cada `<button class="cota" data-id="..." data-nome="..." data-valor="...">`. Para mudar o valor, altere o `data-valor` e o texto de `.cota-valor`. O `data-id` precisa ser único e sem espaço — é ele que identifica o item no carrinho.

Para acrescentar uma cota nova, copie um `<li>` inteiro, troque `data-id`, `data-nome`, `data-valor`, o nome visível, o valor visível e a descrição. Não há limite de quantidade em lugar nenhum: o carrinho aceita repetição por natureza.

## Publicação

GitHub Pages, branch `main`, pasta raiz.
