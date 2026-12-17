---
name: leads-e-temperatura
description: "De onde vêm os leads e quais estão quentes, mornos ou frios, com o TracerAtops: origem por canal, campanha ou anúncio, temperatura de cada origem e custo por lead. Use quando o usuário perguntar de onde vêm os leads, que anúncio traz os melhores leads, quantos leads quentes tem, quem está pronto para comprar ou quanto custa cada lead."
---

# TracerAtops · Leads e temperatura

Lead barato que nunca esquenta sai caro. Mostre quantidade **e** qualidade. Use as regras da skill `usar-traceratops`.

## 1. Coletar
- **De onde vêm**: `origem_dos_leads` com `nivel=campanha` (ou `canal`, `conjunto`, `anuncio`). Cada origem já vem com quantos leads estão hoje em cada temperatura.
- **Quanto custam**: `desempenho_anuncios` com `objetivo=leads`. Traz os leads que a plataforma diz ter gerado (`reportado.leads`) e os rastreados (`rastreado.leads`), com o custo de cada um.
- **Retrato da base**: `leads_por_temperatura` (contagem por nível, e os de maior score do nível pedido).
- **Quem apresentou a marca**: `origem_dos_leads` com `criterio=primeiro_clique`. Compare com o padrão (último clique) se a resposta mudar a decisão.

## 2. Ler
- Níveis: `FRIO` → `MORNO` → `QUENTE` → `MUITO_QUENTE` → `CLIENTE`. O score soma pontos por ação (visita, vídeo, e-mail, carrinho, checkout).
- `quentesPercentual` é a régua de qualidade. O melhor anúncio de leads é o que tem **custo por lead quente** mais baixo: gasto ÷ (quentes + muito quentes + clientes). Calcule em código e só com 20 leads ou mais na origem.
- A temperatura é a de **hoje**. Leads que entraram ontem ainda não tiveram tempo de esquentar: não compare uma campanha nova com uma antiga por isso.
- `reportado.leads` maior que `rastreado.leads` costuma ser formulário instantâneo do Meta, que não passa pelo site, ou UTM faltando.
- `SEM_SCORE` é contato sem pontuação ainda, não lead ruim.

## 3. Entregar
1. Uma frase: que origem traz mais leads e qual traz os melhores (quando são diferentes, essa é a notícia).
2. Painel (skill `painel-visual`): barras de origem dos leads, barra de temperatura e, para os anúncios citados, a capa.
3. O que fazer com cada grupo: quentes e muito quentes, contato rápido; mornos, conteúdo e prova; frios, sem esforço manual.

Os contatos vêm mascarados. Para ligar ou mandar mensagem, o usuário abre a lista no painel do TracerAtops, filtrada pelo nível: não tente reconstruir nome, e-mail ou telefone.
