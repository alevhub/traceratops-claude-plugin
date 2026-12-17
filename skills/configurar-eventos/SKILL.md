---
name: configurar-eventos
description: "Configura e confere o envio de eventos do TracerAtops para o Meta (API de Conversões, CAPI) e para o Google Ads: quais eventos enviar, conta, pendências, entregas e erros. Use quando o usuário quiser mandar vendas ou leads para o Meta ou o Google, configurar CAPI ou conversões, ou perguntar por que os eventos não chegam."
---

# TracerAtops · Envio de eventos para Meta e Google

O TracerAtops envia pelo servidor os eventos rastreados no site, para a plataforma saber quem comprou e otimizar os anúncios. Destinos disponíveis hoje: **Meta** (API de Conversões) e **Google Ads**. TikTok, Pinterest e outros aparecem nas análises pela UTM, mas não recebem eventos: se pedirem, diga isso.

## 1. Conferir
Sempre comece por `status_envio_eventos`. Ele traz por plataforma: `envioLigado`, `credenciaisCompletas`, `conta`, `eventosEnviados`, `pendencias`, as `entregas` e as ações de conversão do Google.

## 2. Escolher os eventos
Recomende pouco e bom. Para a maioria:

| O que aconteceu | Evento interno | Meta | Google |
|---|---|---|---|
| Comprou | `purchase_approved` | Purchase | ação de compra |
| Virou lead | `lead_capture` | Lead | ação de lead |
| Iniciou o checkout | `initiate_checkout` | InitiateCheckout | opcional |

Os outros estão em `eventosDisponiveis`. `page_view` só se o usuário pedir: gera muito volume e ajuda pouco.

## 3. Configurar
1. **Conta**: o ID do Pixel (conjunto de dados) do Meta ou o ID da conta do Google Ads. São números, podem vir pelo chat.
2. **Credenciais**: o token da API de Conversões do Meta e o acesso do Google são cadastrados **só no painel do TracerAtops, nas integrações**. Nunca peça nem aceite token, senha ou segredo no chat; se a pessoa colar um, oriente a gerar outro.
   - O token do Meta é gerado no Gerenciador de Eventos, nas configurações do conjunto de dados, na parte da API de Conversões.
3. **Google**: cada evento precisa de uma ação de conversão. Use os ids de `acoesDeConversaoGoogle`, mostrando os nomes para o usuário escolher. Lista vazia: ele precisa criar no Google Ads uma ação de conversão importada, por cliques.
4. **Confirme em uma mensagem**: plataforma, conta, eventos e se o envio será ligado. Depois do sim, `configurar_envio_eventos` com `confirmadoPeloUsuario=true`.
5. Leia `pendencias` na resposta. Faltando credencial, os eventos ficam salvos e o envio não liga: diga o que falta e onde, e ofereça ligar depois.

Se a ferramenta pedir para reconectar, é a permissão nova: desconectar e conectar o TracerAtops no Claude, aprovando a configuração de eventos.

## 4. Conferir se chegou
Com o envio ligado e depois de um evento real (um lead ou uma compra de teste), chame `status_envio_eventos` com `dias=1`:

| Situação | Significa | O que fazer |
|---|---|---|
| `SENT` | a plataforma aceitou | conferir também no Gerenciador de Eventos ou no Google Ads (pode levar algumas horas) |
| `SKIPPED` "sem gclid, gbraid ou wbraid" | a pessoa não veio de um anúncio do Google | normal; se todos caem aqui, a marcação automática (gclid) está desligada no Google Ads |
| `SKIPPED` "não permitido" | o evento está desligado | ligar, se o usuário quiser |
| `FAILED` | recusado, com o motivo | token vencido, ID errado ou ação inválida; há nova tentativa automática |
| nada aparece | nenhum evento desse tipo desde que ligou | ver em `resumo_periodo` se o evento está sendo rastreado |

## Cuidado com a contagem em dobro
Se o site também dispara o pixel do Meta no navegador para o mesmo evento, o Meta só junta os dois quando têm o mesmo `event_id`. Pergunte se há pixel instalado antes de ligar Purchase ou Lead; havendo, combine com quem cuida do site para usar o mesmo `event_id`, ou deixe esse evento só em um dos lados.

## Não fazer
- Ligar, desligar ou trocar eventos sem a confirmação do usuário: isso muda o que as campanhas otimizam.
- Prometer que o envio melhora o resultado. Ele dá dados melhores à plataforma; o efeito aparece com o tempo e depende das campanhas.
