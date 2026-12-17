---
name: analise-campanhas
description: "Anúncio vencedor e anúncio perdedor com o TracerAtops: gasto do Meta Ads e do Google Ads cruzado com os leads e as vendas rastreados, ROAS, ROI, custo por lead e por venda, papel na jornada e a capa de cada anúncio. Use quando o usuário perguntar qual anúncio, conjunto ou campanha funciona, onde colocar verba, o que pausar, qual o ROI ou ROAS real, ou quiser ver os anúncios."
---

# TracerAtops · Análise de anúncios

Responde "onde meu dinheiro vira venda e o que fazer com cada anúncio". Use as regras da skill `usar-traceratops`.

## 1. Coletar
1. `desempenho_anuncios` no nível pedido (padrão `anuncio`). Passe `plataforma` se o usuário citar uma e `objetivo=leads` se o negócio vive de captação.
   - `margemPercentual`: passe se o usuário já disse a margem. Sem ela, o ROI ignora o custo do produto: entregue assim mesmo, avise em uma frase e ofereça refazer com a margem.
   - `roasMinimo`: passe se o usuário tem uma meta.
2. `ver_anuncios` para os anúncios que vão aparecer na resposta (até 6, separados por plataforma), com `miniaturaParaPainel=true` se houver painel. **Nome de anúncio não diz nada para quem decide: mostre a capa.** Olhe as imagens que vêm na resposta.
3. Para dizer se melhorou ou piorou, repita o passo 1 no período anterior de mesmo tamanho.

Muitos anúncios: comece por `nivel=campanha` e desça para `anuncio` nas campanhas que importam. Campanhas do TikTok e de outros canais sem gasto conectado aparecem em `listar_campanhas`.

## 2. Ler a classificação
O servidor já classifica cada item e explica o `motivo`. Não invente outra régua.

| Classificação | O que significa | O que sugerir |
|---|---|---|
| `VENCEDOR` | retorno igual ou acima da média da conta e do mínimo, com volume | aumentar verba aos poucos e criar variações da mesma ideia |
| `APOIO_NA_JORNADA` | parece ruim no último clique, mas participa das vendas que outros fecham | **não cortar**; julgar por quantas vendas inicia e assiste |
| `MANTER` | nem bom nem ruim no período | observar |
| `PERDEDOR` | gastou bastante e nem somando todas as vendas em que participou se paga | pausar ou trocar o criativo |
| `AMOSTRA_PEQUENA` | cedo para dizer | esperar; dizer quanto falta |
| `SEM_RASTREIO` | teve clique e nenhuma visita rastreada: falta UTM | corrigir a UTM (skill `utms-rastreamento`), não julgar |

## 2b. Na jornada de quem comprou (sempre)
Toda análise de anúncios mostra o bloco `jornadaDosCompradores` de `desempenho_anuncios`, **mesmo quando ninguém ali fechou venda**. Ele traz tudo o que apareceu na jornada das compras do período: anúncio, UTM sem anúncio (Reel, Direct, ManyChat), e-mail, orgânico e direto.
- **Só jornadas de compradores.** Visitas de quem não comprou não entram aqui; ficam em `rastreado.visitas`, e precisam vir rotuladas como visitas.
- **Participou não é gerou a venda.** Separe, com rótulo, `iniciou` e `assistiu` (participou) de `fechou` e `unicoToque` (o que o último clique credita).
- `anuncioDaPlataforma=false` é toque sem anúncio correspondente no Meta/Google: mostre com "sem anúncio", não esconda.
- Um anúncio que o usuário perguntou e que não aparece no bloco: diga "não apareceu em nenhuma das N compras", com N = `jornadaDosCompradores.compras`.

`utmsSemAnuncio` com muitas visitas significa que parte do resultado não está ligada a nenhum anúncio. Avise: os ROAS acima podem estar subestimados.

## 3. Explicar por que venceu
Compare a capa e o texto dos vencedores com os dos perdedores: formato, gancho, promessa, pessoa ou produto em cena. Diga o que se repete, como **hipótese para testar**, não como certeza: o número mostra que vendeu, não por quê.

## 4. Entregar
1. **A conclusão em uma frase**, com o número: "O Vídeo depoimento devolve R$ 6,00 para cada R$ 1,00".
2. **Painel** (skill `painel-visual`), sempre que houver mais de um anúncio: cartões com a capa, a classificação, gasto, receita, ROAS e ROI; o gráfico de investido × receita; e o bloco `papel` com a jornada dos compradores. Uma tabela em texto não substitui o painel.
3. **Até 3 ações**, cada uma com o número que a sustenta, e quando olhar de novo (o tempo mediano até a compra, de `metricas_jornada`; decidir antes disso é cedo).

A mudança é feita pelo usuário no gerenciador de anúncios: o conector não pausa nem altera anúncios.

## Termos, em uma frase cada
- **ROAS**: receita ÷ investido. 3x = voltou R$ 3 para cada R$ 1.
- **ROI**: quanto sobrou sobre o investido. ROAS 3x sem contar custos é ROI de 200%; com margem de 40%, é 20%.
- **Custo por lead / custo por venda**: investido ÷ leads ou ÷ vendas. **CAC** (nos totais): investido ÷ todas as vendas.
- **Retorno total**: toda a receita rastreada ÷ investido, inclusive vendas sem anúncio.

## Não fazer
- Chamar de perdedor um item `SEM_RASTREIO`, `AMOSTRA_PEQUENA` ou `APOIO_NA_JORNADA`.
- Misturar o ROAS da plataforma (`reportado`) com o do TracerAtops (`rastreado`) sem dizer qual é qual.
- Somar leads ou vendas de itens "com participação": a mesma venda aparece em vários.
- Misturar visitas de todo mundo com a jornada dos compradores na mesma coluna sem dizer qual é qual.
