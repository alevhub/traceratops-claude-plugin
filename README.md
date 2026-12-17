# TracerAtops para o Claude

Descubra quais anúncios dão dinheiro de verdade. O TracerAtops rastreia as visitas, os leads e as vendas do seu site e cruza tudo com o que você gasta no Meta Ads e no Google Ads. Com este plugin, você pergunta e o Claude responde com números, gráficos e a capa de cada anúncio.

## O que você pode pedir

**Anúncios**
- "Qual anúncio está ganhando e qual está perdendo dinheiro?" Vencedores e perdedores com a capa, gasto, receita, ROAS, ROI e o motivo.
- "Onde coloco mais verba?" Quem vende, quem ajuda a vender e quem só gasta.
- "Minha margem é 40%. Qual o ROI real?" Lucro por anúncio, com o custo do produto.

**O que as plataformas não mostram**
- "Que anúncios o Meta diz que não vendem, mas participam das vendas?" Quem inicia e quem ajuda no meio da jornada.
- "O que o Meta e o Google não estão mostrando?" O que a plataforma reporta e o que foi rastreado, campanha a campanha.

**Leads**
- "De onde vêm meus leads?" e "Que anúncio traz os leads mais quentes?" Origem, custo e temperatura.
- "Quantos leads quentes eu tenho?" Frios, mornos, quentes e clientes.

**Jornada e vendas**
- "O que meu cliente vê antes de comprar?" Caminhos, tempo e número de toques até a compra.
- "Mostre a jornada da maior venda da semana." Linha do tempo com cada anúncio e e-mail.
- "Quanto cada vendedor vendeu pelo link dele?" Vendas pelo `agent` do primeiro clique.

**Configuração**
- "Manda minhas vendas e leads para o Meta." Envio de eventos para a API de Conversões do Meta (CAPI) e para o Google Ads.
- "Por que meus eventos não chegam no Google?" Entregas, recusas e o que corrigir.
- "Me dá a UTM certa para os meus anúncios." Modelos prontos e os anúncios sem rastreio.

Não sabe por onde começar? Pergunte **"o que dá para fazer?"**.

## Instalar

**Claude Code**
```
/plugin marketplace add alevhub/traceratops-claude-plugin
/plugin install traceratops@traceratops
```

**Claude (web e desktop)**: Customize > Plugins > adicionar marketplace `alevhub/traceratops-claude-plugin`.

Depois conecte o conector **TracerAtops**: faça login e escolha a empresa.

## O que sua conta precisa ter

| Para ver | Precisa de |
|---|---|
| Visitas, leads e jornada | assinatura ativa e o rastreamento instalado no site |
| Vendas, receita e atribuição | as compras chegando pela integração de vendas |
| Gasto, ROAS, ROI e a capa dos anúncios | Meta Ads e/ou Google Ads conectados no painel |
| Cada venda ligada ao anúncio certo | as UTMs do modelo abaixo |
| Envio de eventos | credenciais do Meta ou do Google cadastradas no painel |

**UTMs do Meta Ads** (campo Parâmetros de URL do anúncio):
```
utm_source=facebook&utm_medium=paid&utm_campaign={{campaign.id}}&utm_term={{adset.id}}&utm_content={{ad.id}}
```
**UTMs do Google Ads** (campo Sufixo do URL final):
```
utm_source=google&utm_medium=cpc&utm_campaign={campaignid}&utm_term={adgroupid}&utm_content={creative}
```

## Skills incluídas

| Skill | Para quê |
|---|---|
| `comecar` | confere a conta e mostra por onde começar |
| `analise-campanhas` | anúncio vencedor e perdedor, ROAS, ROI e onde pôr verba |
| `plataformas-vs-vendas` | o que o Meta e o Google reportam e o que foi vendido |
| `leads-e-temperatura` | origem, custo e temperatura dos leads |
| `jornada-de-compra` | caminhos, tempo e toques até a compra |
| `vendas-por-agent` | vendas por vendedor, afiliado ou parceiro |
| `configurar-eventos` | envio de eventos para o Meta (CAPI) e o Google Ads |
| `utms-rastreamento` | UTMs prontas e anúncios sem rastreio |
| `diagnostico-atribuicao` | raio-x completo do período |
| `painel-visual` | painel com gráficos e a capa dos anúncios |
| `usar-traceratops` | que ferramenta usar e como ler os números |

## Segurança e dados
- **Nada muda nas suas campanhas.** O conector não cria, pausa nem edita anúncios.
- A única configuração que ele altera é a de quais eventos são enviados ao Meta e ao Google, só depois da sua confirmação no chat e para quem tem permissão de escrita na empresa.
- **Nunca cole tokens ou senhas no chat.** As credenciais são cadastradas no painel do TracerAtops.
- O plugin acessa, por `api.traceratops.com`, os dados da conta que você autorizar. Nome, e-mail, telefone e CPF/CNPJ de contatos chegam mascarados. O plugin não guarda dados por conta própria.
- [Política de privacidade](https://www.traceratops.com/privacy-policy) · [Termos de uso](https://www.traceratops.com/terms)
