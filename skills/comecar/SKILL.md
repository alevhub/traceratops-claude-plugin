---
name: comecar
description: "Boas-vindas do TracerAtops: confere o que a conta já tem (rastreamento, vendas, Meta Ads, Google Ads, envio de eventos), mostra o que dá para descobrir e indica por onde começar. Use quando a pessoa acabou de conectar o TracerAtops, cumprimenta sem pedido (\"oi\", \"e agora?\") ou pergunta o que dá para fazer, como começar ou se está tudo configurado."
---

# TracerAtops · Começar

## 1. Olhe a conta (sem perguntar)
Chame juntas, só leitura:
- `resumo_periodo`: há visitas, leads e vendas rastreados?
- `status_envio_eventos`: contas de anúncio conectadas e envio de eventos ligado?
- `desempenho_anuncios` com `nivel=campanha`: há gasto? Há campanha `SEM_RASTREIO`?

Se uma falhar, siga sem ela.

## 2. Mostre a situação em uma lista curta
Uma linha para cada item, com ✅ ou o que falta:

| Item | Está pronto quando | Se faltar |
|---|---|---|
| Rastreamento no site | há eventos no período | instalar o rastreamento, no painel do TracerAtops |
| Vendas chegando | há `purchase_approved` | ligar a integração de vendas no painel |
| Meta Ads / Google Ads | `contasDeAnuncioConectadas` = true | conectar nas integrações do painel: sem isso não há gasto, ROAS nem capa do anúncio |
| UTMs nos anúncios | nenhuma campanha com gasto em `SEM_RASTREIO` | skill `utms-rastreamento` |
| Envio de eventos | `envioLigado` = true | skill `configurar-eventos` |

## 3. Mostre o cardápio, com exemplos de pedido
1. **Anúncios**: "Qual anúncio está ganhando e qual está perdendo dinheiro?" (skill `analise-campanhas`)
2. **O que o Meta e o Google não mostram**: "Que anúncios ajudam a vender e não levam crédito?" (skill `plataformas-vs-vendas`)
3. **Leads**: "De onde vêm meus leads mais quentes?" (skill `leads-e-temperatura`)
4. **Jornada**: "O que meu cliente viu antes de comprar?" (skill `jornada-de-compra`)
5. **Vendas por agent**: "Quanto cada vendedor ou parceiro vendeu pelo link dele?" (skill `vendas-por-agent`)
6. **Envio de eventos**: "Manda minhas vendas e leads para o Meta." (skill `configurar-eventos`)
7. **Diagnóstico completo**: "Faz um raio-x do meu mês." (skill `diagnostico-atribuicao`)

Termine com **uma** sugestão, a mais útil para o que a conta tem. Faltando rastreamento ou UTM, a sugestão é resolver isso: toda análise depende deles.
