# Lava Car Kuster

Site de pedidos do Lava Car Kuster, no ar em [lavacarkuster.com.br](https://lavacarkuster.com.br).

WhatsApp: (28) 99921-4001

## Como o cliente usa

1. Navega pelas abas: Lavagem, Limpeza interna, Motor, chassi e pintura, Polimento e vidros, Moto.
2. Toca nos serviços para adicionar ao pedido e vê o total estimado.
3. Abre o pedido, preenche os dados (nome, veículo, tipo, dia preferido, observações).
4. Envia pelo WhatsApp com a mensagem já montada, ou copia a mensagem.

## Como funciona

É um único arquivo, o `index.html`, sem servidor e sem banco de dados, publicado pelo GitHub Pages a partir da `main` (o domínio está no `CNAME`). O botão do WhatsApp é um link `https://wa.me/NUMERO?text=MENSAGEM`, montado em JavaScript.

## Como editar

Tudo fica no topo do `<script>` em `index.html`:

- `WHATSAPP`: número com 55 + DDD, só dígitos.
- `SERVICOS`: categoria, id, nome, preço, descrição, ícone e foto de cada serviço. `apartir: true` mostra "a partir de" no preço.

As fotos próprias ficam em `fotos/` (`foto: "fotos/nome.jpg"`). Parte dos serviços ainda usa fotos do Pexels por link.

## Demonstração

`demo.mp4` é da primeira versão do site, com preços de exemplo e o layout antigo.
