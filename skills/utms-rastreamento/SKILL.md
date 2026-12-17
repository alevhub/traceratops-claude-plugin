---
name: utms-rastreamento
description: "UTMs certas para o TracerAtops ligar cada venda ao anúncio: modelos prontos para Meta Ads, Google Ads, e-mail, WhatsApp e parceiros, e como achar e corrigir anúncios sem rastreio. Use quando o usuário pedir UTM ou link rastreado, quando aparecer SEM_RASTREIO ou utmsSemAnuncio, ou quando as vendas não baterem com os anúncios."
---

# TracerAtops · UTMs e rastreamento

O TracerAtops liga a venda ao anúncio pelo **ID** na UTM. Com o ID certo, gasto, capa, leads e vendas se encontram sozinhos, mesmo que o anúncio mude de nome.

| UTM | Leva |
|---|---|
| `utm_campaign` | ID da campanha |
| `utm_term` | ID do conjunto ou grupo de anúncios |
| `utm_content` | ID do anúncio |
| `agent` (opcional) | quem trouxe a pessoa (skill `vendas-por-agent`) |

## Modelos prontos (copiar inteiros)

**Meta Ads**: no anúncio, em Rastreamento, campo Parâmetros de URL:
```
utm_source=facebook&utm_medium=paid&utm_campaign={{campaign.id}}&utm_term={{adset.id}}&utm_content={{ad.id}}
```

**Google Ads**: nas configurações da conta ou da campanha, em Opções de URL, campo Sufixo do URL final:
```
utm_source=google&utm_medium=cpc&utm_campaign={campaignid}&utm_term={adgroupid}&utm_content={creative}
```
Deixe a marcação automática ligada: ela cria o `gclid`, necessário para enviar conversões ao Google.

**E-mail, WhatsApp, bio e parceiros** (sem macro, valores fixos):
```
?utm_source=email&utm_medium=email&utm_campaign=lancamento-dezembro
?utm_source=whatsapp&utm_medium=mensagem&utm_campaign=lancamento-dezembro
?utm_source=parceiro&utm_medium=indicacao&utm_campaign=lancamento-dezembro&agent=maria
```

Os nomes dos menus mudam de vez em quando. Se o usuário não achar o campo, peça um print.

## Achar o que está sem rastreio
1. `desempenho_anuncios` com `nivel=anuncio`.
2. Itens `SEM_RASTREIO`: têm clique na plataforma e nenhuma visita rastreada. Liste com nome, gasto e capa (`ver_anuncios`), do maior gasto para o menor.
3. `utmsSemAnuncio`: visitas pagas cuja UTM não corresponde a nenhum anúncio. Causas comuns:
   - texto livre na UTM (`utm_campaign=black-friday`) diferente do nome do item: trocar pelo modelo acima;
   - macro de uma plataforma usada na outra (`{{campaign.id}}` no Google);
   - dois anúncios com o mesmo nome e sem ID: não dá para saber qual vendeu;
   - anúncio de uma conta que não está conectada.

## Erros que custam caro
- Editar a UTM vale **daqui para a frente**: vendas passadas continuam como estão. Diga isso antes de o usuário mexer.
- No Meta, trocar os parâmetros de URL de um anúncio ativo pode mandá-lo de novo para análise. Melhor corrigir primeiro os de maior gasto, ou já criar os próximos com o modelo.
- UTM em link **dentro do próprio site** quebra a jornada: parece que a pessoa veio de uma campanha nova.
- Encurtador ou redirecionamento que descarta o que vem depois do `?` apaga tudo. Teste o link até o fim.

## Conferir
Abra o link final no navegador, veja se a UTM continua no endereço e, alguns minutos depois, procure a visita em `listar_eventos` com `apenasComOrigem=true`.
