---
name: plataformas-vs-vendas
description: "Compara o que o Meta Ads e o Google Ads reportam com as vendas que o TracerAtops rastreou, campanha a campanha, e mostra os canais que vendem fora dos anúncios. Use quando o usuário perguntar o que o Meta ou o Google não mostram, se o ROAS da plataforma é real, ou por que os números da plataforma e do caixa não batem."
---

# TracerAtops · Plataformas versus vendas reais

Mostra onde o Meta Ads e o Google Ads contam diferente das vendas rastreadas e o que acontece fora deles. Use as regras da skill `usar-traceratops`.

## Antes de começar
Esta análise precisa de pelo menos uma conta de anúncios conectada no TracerAtops. Chame `comparar_com_plataformas` (com `plataforma=Meta` ou `Google` se o usuário citar uma). Em `plataformas`, veja o `status` de cada uma: se nenhuma estiver conectada, diga isso, explique que a conexão é feita no painel do TracerAtops e ofereça, enquanto isso, o `relatorio_atribuicao` por canal.

## 1. Ler a resposta
- **Totais por plataforma** (`plataformas`): gasto, conversões e valor que a plataforma reporta versus compras influenciadas e receita linear rastreadas.
- **Por campanha** (`campanhas`): `receitaInfluenciadaRastreada`, `receitaUltimoCliqueRastreada`, `receitaLinearRastreada`, `roasLinearRastreado`, `diferencaConversoes` e a `leitura` pronta do servidor. Use a `leitura` como ponto de partida, sem contradizê-la.
- **Fora das plataformas** (`canaisForaDasPlataformas`): e-mail, orgânico, WhatsApp, referência e direto, com receita linear e % da receita. É o que nenhum gerenciador de anúncios mostra.

## 2. Explicar as diferenças sem acusar ninguém
A plataforma e o TracerAtops medem coisas diferentes:
- A plataforma conta **conversões que ela atribui a si** (inclui visualização, janelas próprias e modelagem).
- O TracerAtops conta **vendas aprovadas rastreadas no site**, com todos os toques da jornada.
Diferença não é erro de nenhum dos dois. O valor está em ver **qual campanha a plataforma subestima** (vende mais do que ela credita) e **qual superestima**.

## 3. O anúncio que "não vende" mas participa
Para o usuário ver quem a plataforma subestima anúncio a anúncio, chame `desempenho_anuncios` (`nivel=anuncio`) e compare `reportado.compras` com `rastreado.vendasComParticipacao`. Os marcados `APOIO_NA_JORNADA` são os que a plataforma tende a mostrar como ruins: diga quantas vendas cada um iniciou e assistiu, e mostre a capa com `ver_anuncios`.

## 4. Entregar
1. **Uma frase-resumo**: por exemplo, "o Meta reporta R$ X; as vendas rastreadas com toque do Meta somam R$ Y".
2. **Subestimadas**: até 3 campanhas que vendem mais do que a plataforma mostra, com o número.
3. **Superestimadas**: até 3 em que a plataforma credita mais do que as vendas rastreadas sustentam.
4. **Fora dos anúncios**: os canais que mais contribuem, com % da receita linear.
5. **O que fazer**: 2 ou 3 ações (ex.: não cortar a campanha subestimada; olhar a superestimada com mais cuidado; investir no canal fora dos anúncios que já vende).

Mostre com a skill `painel-visual`, de preferência num gráfico de barras lado a lado (reportado × rastreado) por campanha.

## Não fazer
- Dizer que a plataforma "mente" ou que o TracerAtops "está certo".
- Somar conversões reportadas com vendas rastreadas.
- Analisar sem conta de anúncios conectada usando estimativa de gasto.
