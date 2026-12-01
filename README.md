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
- Cada cota monta o mesmo código com o campo de valor (tag `54`) preenchido e o CRC recalculado. O valor já chega preenchido no app.
- Recebedor: **IVAN ROBERTO MEIRELLES** · Inter · `ivanmeirellespix@gmail.com`

## Editar

Tudo o que muda com frequência está no topo do `<script>`, dentro de `index.html`:

- `CHAVE`: a chave Pix exibida como texto
- `CONVITE_URL`: link de volta para o convite ou formulário de presença. Vazio esconde o link.
- `PIX_BASE`: o código Copia e Cola do banco. Se trocar de chave, gere um código novo no app e substitua aqui.

As cotas ficam no HTML, em cada `<button class="cota" data-copiar="VALOR">`. Para mudar o valor, altere o `data-copiar` e o texto de `.cota-valor`.

## Publicação

GitHub Pages, branch `main`, pasta raiz.
