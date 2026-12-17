---
name: diagnostico-atribuicao
description: "Checkup completo de atribuição com o TracerAtops: volume, de onde vem a receita, o que o último clique esconde, o que as plataformas não mostram e como o cliente compra, terminando em ações. Use quando o usuário pedir diagnóstico, checkup, análise geral, relatório do mês ou \"como estão minhas vendas e campanhas\"."
---

# TracerAtops · Diagnóstico de atribuição

Entrega um diagnóstico curto, com números da própria conta, que termina em ações concretas. Use as regras da skill `usar-traceratops`. Período padrão: últimos 30 dias (ou o que o usuário pedir).

## 1. Coletar
1. `resumo_periodo`: volume, compras e faturamento. Sem compras, pare aqui e explique o que falta (skill `usar-traceratops`, "Por onde começar").
2. `relatorio_atribuicao` com `dimensao=canal` e `modelo=linear`: de onde vem a receita.
3. `comparar_modelos_atribuicao` com `dimensao=canal`: quem o último clique subestima ou superestima.
4. `desempenho_anuncios` (`nivel=campanha`): gasto, leads, vendas, ROAS, ROI e classificação de cada campanha. Sem conta de anúncios conectada, `listar_campanhas`.
5. `comparar_com_plataformas`, só se houver Meta ou Google conectado (veja `plataformas` no passo 4).
6. `metricas_jornada`: tempo e número de toques até comprar.
7. `origem_dos_leads` (`nivel=canal`): de onde vêm os leads e quantos estão quentes.
8. Opcional: `caminhos_de_conversao` com `topPercentualTicket=20`, para ver como compram os melhores clientes.

Confira `amostra.truncado` em cada resposta antes de seguir.

## 2. Ler
- **Concentração:** que % da receita linear vem do canal principal. Acima de 70% é dependência; vale dizer.
- **Último clique vs linear:** canais com `variacaoPercentualVsUltimoClique` alta são os que "ajudam e não levam crédito" (costumam ser topo de funil, e-mail, orgânico). Os que perdem crédito no linear dependem de quem trouxe a pessoa antes.
- **Plataformas vs vendas:** campanhas com mais receita rastreada do que a plataforma reporta estão sendo subestimadas; o contrário, superestimadas. Canais fora das plataformas mostram o que nenhum gerenciador de anúncios conta.
- **Jornada:** tempo mediano até comprar define a janela certa e a paciência antes de cortar uma campanha. Muitas jornadas com vários toques indicam que olhar só o último clique distorce.

## 3. Entregar
Seis blocos, nesta ordem:
1. **Resumo do período**: compras, faturamento e o canal que mais gera receita (com %).
2. **O que o último clique esconde**: 1 a 3 canais ou campanhas com a diferença em R$ ou %.
3. **O que as plataformas não mostram** (se houver Meta/Google conectado): a maior divergência e o peso dos canais fora dos anúncios.
4. **Como o cliente compra**: tempo mediano, toques medianos e o caminho mais comum.
5. **Leads**: quantos, de onde vêm e que origem traz os mais quentes.
6. **Próximas ações**: 3 a 5, priorizadas, cada uma com o número que a sustenta e como medir no próximo diagnóstico.

Mostre no painel da skill `painel-visual`; no texto, só a conclusão e a primeira ação. Com menos de 30 compras no período, diga que a amostra é pequena e trate as conclusões como sinais, não certezas.

## Não fazer
- Inventar benchmark de ROAS ou de "taxa média do mercado".
- Estimar gasto ou ROAS sem contas de anúncio conectadas.
- Recomendar cortar uma campanha só pelo último clique, sem olhar o linear e o papel dela na jornada.
