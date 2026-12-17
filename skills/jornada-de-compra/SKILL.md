---
name: jornada-de-compra
description: "Como o cliente chega até a compra com o TracerAtops: caminhos mais comuns, tempo e toques até converter, jornada dos clientes de maior ticket e a jornada completa de uma venda. Use quando o usuário perguntar quanto tempo o cliente leva para comprar, qual o caminho mais comum, como compram os melhores clientes ou o que uma venda específica viu antes."
---

# TracerAtops · Jornada de compra

Mostra o caminho real até a compra, para o usuário ajustar janela, verba e mensagens por etapa. Use as regras da skill `usar-traceratops`.

## 1. Escolher o recorte
- **Geral:** `metricas_jornada` (tempo médio, mediano e p90, toques, % multicanal, % com toque pago e distribuições) e `caminhos_de_conversao` com `nivel=canal`.
- **Melhores clientes:** `caminhos_de_conversao` com `topPercentualTicket=20` (ou `ticketMinimo` se o usuário der um valor). Compare com o geral.
- **Uma campanha ou canal:** os mesmos, com o filtro `canal`, `campanha` ou `fonte`.
- **Exemplos reais:** `buscar_conversoes` (`ordenarPor=valor` para as maiores; `dias` para as mais longas) e, para uma delas, `jornada_do_cliente` com o `compraId`.

Se o tempo até converter de muita gente passar da janela (padrão 30 dias), repita com `janelaDias` maior (até 90) e diga que mudou.

## 2. Ler
- **Tempo:** a mediana é o "normal"; o p90 é quanto esperar antes de julgar uma campanha nova.
- **Toques:** jornadas com 1 toque são compra por impulso ou cliente que já conhecia a marca; com muitos toques, o último clique distorce mais.
- **Caminhos:** o caminho mais comum mostra a ordem que funciona (ex.: Meta descobre, Google busca, Direto compra). Repare quem aparece no começo e quem aparece no fim.
- **Maior ticket:** se os melhores clientes têm caminho diferente (mais toques, outro canal no começo), isso é uma alavanca de verba e de mensagem.

## 3. Entregar
1. **Como seu cliente compra**: tempo mediano, toques medianos, % multicanal.
2. **Os 3 caminhos mais comuns**, com % das compras e ticket médio.
3. **Melhores clientes** (se pedido ou relevante): o que muda no caminho.
4. **Uma jornada exemplo**, em linha do tempo: toques com dias antes da compra e o crédito do toque no modelo linear.
5. **O que fazer**: janela de atribuição recomendada, quanto esperar antes de julgar campanhas e onde reforçar a mensagem.

Na jornada individual, o comprador aparece mascarado: não tente identificar a pessoa. Mostre com a skill `painel-visual` (linha do tempo para a jornada, barras para caminhos e distribuições).

## Não fazer
- Tirar conclusão de caminho com poucas compras (menos de 5 por caminho): diga que é sinal fraco.
- Confundir "dias até converter" com tempo de sessão.
