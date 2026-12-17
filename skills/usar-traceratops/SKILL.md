---
name: usar-traceratops
description: "Guia de uso do conector TracerAtops: qual ferramenta usar para cada pergunta, como ler os modelos de atribuição e as regras de dados. Use em qualquer pedido sobre vendas, campanhas, anúncios, canais, ROAS, atribuição ou jornada de compra rastreados pelo TracerAtops."
---

# TracerAtops · Como usar o conector

O conector TracerAtops junta três coisas da empresa conectada: os eventos rastreados no site (visitas, cliques, leads, checkout, compras), os anúncios do Meta Ads e do Google Ads (gasto, resultado, capa) e a jornada que liga um ao outro. As consultas são só leitura. A única ferramenta que altera algo é `configurar_envio_eventos`, sempre com confirmação. Nenhuma mexe em campanhas. Fale com o usuário em português do Brasil, sem jargão técnico (nada de "MCP", "API", "endpoint" na conversa).

## Por onde começar
Na primeira pergunta da conversa, chame `resumo_periodo` do período pedido (ou dos últimos 30 dias). Ele mostra se há dado para analisar:
- **Sem eventos:** o rastreamento ainda não está instalado ou não recebe visitas. Diga isso e pare. Não invente análise.
- **Eventos, mas nenhuma compra (`purchase_approved`):** a integração de vendas ainda não envia compras. Dá para falar de tráfego e leads, mas não de atribuição, caminhos ou jornada.
- **Compras presentes:** siga com a ferramenta da pergunta.

## Qual ferramenta para cada pergunta

| O usuário quer | Ferramentas |
|---|---|
| Como foi o mês, volume de visitas, leads e vendas | `resumo_periodo` |
| Anúncio vencedor ou perdedor, ROAS, ROI, custo por lead, onde pôr verba | `desempenho_anuncios`: skill `analise-campanhas` |
| Ver o anúncio (capa, texto, prévia) | `ver_anuncios`, com o `anuncioId` de `desempenho_anuncios` |
| De onde vêm os leads e quais são os melhores | `origem_dos_leads`: skill `leads-e-temperatura` |
| Leads quentes, mornos e frios | `leads_por_temperatura`: skill `leads-e-temperatura` |
| Vendas por vendedor, afiliado ou agent | `vendas_por_agent`: skill `vendas-por-agent` |
| Mandar eventos para o Meta (CAPI) ou o Google, ou saber por que não chegam | `status_envio_eventos`, `configurar_envio_eventos`: skill `configurar-eventos` |
| UTM, link rastreado, anúncio sem rastreio | skill `utms-rastreamento` |
| Campanhas de qualquer canal (TikTok, e-mail, parceiros), com ou sem conta conectada | `listar_campanhas` |
| De onde vem a receita, por canal ou campanha | `relatorio_atribuicao` (modelo `linear` por padrão) |
| Último clique engana? Quem ajuda e não leva crédito? | `comparar_modelos_atribuicao` |
| O que o Meta e o Google não mostram, ROAS real | `comparar_com_plataformas`: skill `plataformas-vs-vendas` |
| Quais anúncios iniciam ou fecham jornadas | `papel_dos_anuncios` |
| Caminho mais comum até a compra, clientes de maior ticket | `caminhos_de_conversao` (`topPercentualTicket` ou `ticketMinimo`): skill `jornada-de-compra` |
| Quanto tempo e quantos toques até comprar | `metricas_jornada` |
| Exemplos de compras, maior venda da semana | `buscar_conversoes` (`ordenarPor=valor`) |
| Tudo o que uma compra específica viu | `buscar_conversoes` para achar o `compraId`, depois `jornada_do_cliente` |
| Investigar algo que as outras não respondem | `listar_eventos` (use `apenasComOrigem=true` para ver só os toques) |
| Checkup completo | skill `diagnostico-atribuicao` |

Filtros comuns: `canal` (Meta, Google, YouTube, TikTok, Email, WhatsApp, Busca orgânica, Referência, Direto; "facebook" e "instagram" contam como Meta), `campanha` (ID da `utm_campaign` ou trecho do nome), `fonte` (`utm_source` exato). Se não souber o nome exato de uma campanha, chame `listar_campanhas` primeiro.

## Modelos de atribuição
Explique o modelo em uma frase sempre que mostrar números de atribuição.
- **Último clique** (`ultimo_clique`): todo o crédito para o último toque não direto. É o que as plataformas costumam mostrar.
- **Primeiro clique** (`primeiro_clique`): todo o crédito para quem trouxe a pessoa pela primeira vez.
- **Linear** (`linear`, padrão): crédito dividido igualmente entre os toques. Boa leitura geral.
- **Decaimento no tempo** (`decaimento_tempo`): mais crédito para toques perto da compra (meia-vida de 7 dias).
- **Em U** (`em_u`): 40% para o primeiro, 40% para o último e 20% dividido entre os do meio.

Conversões podem vir **fracionadas** (ex.: 2,5) porque o crédito é dividido. Isso é esperado: explique, não arredonde para esconder.

## Regras de dados
- **Confira a `amostra` de cada resposta.** Se `truncado=true`, a análise cobriu só parte das compras (`limiteConversoes`): diga isso e, se fizer diferença, reduza o período ou filtre.
- **Leia as `notas`** das respostas e repasse ao usuário as que mudam a interpretação.
- **Gasto, ROAS e ROI só existem com Meta Ads ou Google Ads conectados.** Se `gasto.disponivel=false`, ou `plataformas` disser que não está conectada, não estime gasto nem ROAS: diga que é preciso conectar as contas de anúncio no TracerAtops.
- **Reportado × rastreado**: `reportado` é o que o Meta ou o Google atribuem a si; `rastreado` é venda ou lead registrado pelo TracerAtops. Diga sempre de qual está falando.
- **ROI**: sem `margemPercentual`, ignora o custo do produto. Diga isso.
- **Janela de atribuição** (`janelaDias`, padrão 30, de 1 a 90): diga qual usou. Ciclos de venda longos pedem janela maior.
- **Reembolsos** ficam fora por padrão (`incluirReembolsadas=false`). Só inclua se o usuário pedir.
- **Período máximo de 366 dias** por consulta, no fuso da conta. Valores em **BRL**.
- Dados pessoais vêm mascarados. Não tente reconstruir e-mail, telefone ou nome de quem comprou.
- Faça contas em código quando houver mais que alguns números; nunca de cabeça. Não some conversões de modelos diferentes.
- Ausência de dado não é zero. Canal sem linha significa "sem compra atribuída no período", não "não funciona".

## Limites e erros
- **"Limite de consultas por minuto"**: espere um minuto e continue. Agrupe perguntas para chamar menos ferramentas (cada uma já devolve bastante coisa).
- **Mensagem de assinatura**: a conta precisa de assinatura ativa do TracerAtops. Diga isso e indique o painel do TracerAtops.
- **Pedido para reconectar** (`analytics:manage`): falta a permissão de configurar eventos. Desconectar e conectar o TracerAtops no Claude e aprovar. As consultas seguem funcionando.
- **Campanha Performance Max do Google**: aparece por campanha, não por anúncio. O Google não informa o resultado de cada peça.
- **"Erro interno"**: tente uma vez de novo; se repetir, siga com o que já tem e avise.

## Recomendações
O conector não muda nada nas campanhas. Ao recomendar (pausar, escalar, mudar verba), deixe claro que é uma sugestão baseada nos dados rastreados, com o número que a sustenta, e que a mudança é feita pelo usuário no gerenciador de anúncios.

## Apresentação
Mostre números com a skill `painel-visual`. O texto da resposta fica curto: a conclusão, o número que a sustenta e o próximo passo.
