---
name: vendas-por-agent
description: "Vendas, receita e leads por agent com o TracerAtops, pelo parâmetro agent do link no primeiro clique: vendedor, afiliado, parceiro, influenciador ou assistente. Use quando o usuário perguntar quanto cada vendedor, afiliado ou agent vendeu, quiser comissão ou ranking por link, ou quiser criar links com agent."
---

# TracerAtops · Vendas por agent

O `agent` é um parâmetro do link (`?agent=maria`) que diz quem trouxe a pessoa. O crédito é do **primeiro clique**: quem apresentou a marca leva a venda, mesmo que a compra aconteça dias depois por outro caminho.

## Consultar
1. `vendas_por_agent` com o período. Traz vendas, receita, ticket médio, leads e a principal origem de cada um.
2. Mostre em barras de receita (skill `painel-visual`, bloco `agents`) e diga a regra do primeiro clique em uma frase.

## Ler
- A linha "(sem agent no primeiro clique)" é venda que não começou num link com agent. Não a divida entre os agents.
- `vendasComAgentSoNoEventoDaCompra` acima de zero: a pessoa conheceu a marca por outro caminho e só depois usou um link com agent. Essas vendas **não** foram creditadas ao agent. Se o usuário paga comissão, mostre esse número e deixe a regra para ele decidir.
- Muitos leads e poucas vendas: compare com os outros agents antes de concluir. Pode ser perfil do público ou falta de acompanhamento.
- Reembolsos ficam fora. Para comissão, confirme o período e diga que um reembolso posterior muda o total.

## Criar links
- Um valor curto por pessoa, sem espaço nem acento, sempre igual: `agent=maria`. Maiúscula e minúscula contam como o mesmo.
- Junte às UTMs: `https://site.com/oferta?utm_source=parceiro&utm_medium=indicacao&utm_campaign=ID-ou-nome&agent=maria`
- Não coloque e-mail, telefone ou CPF no `agent`: o link é público.

## Não fazer
- Dar crédito ao agent do último clique quando a pergunta é de primeiro clique.
- Calcular comissão sem o usuário informar a porcentagem e a regra.
