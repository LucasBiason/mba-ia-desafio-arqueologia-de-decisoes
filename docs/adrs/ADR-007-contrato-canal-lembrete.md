# ADR-007 — Separar o job dos provedores com CanalLembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **relates to:** [ADR-006](ADR-006-fila-redis-worker.md)
- **relates to:** [ADR-008](ADR-008-sms-twilio.md)
- **amended by:** [ADR-016](ADR-016-whatsapp-com-fallback-sms.md)

## Contexto

O job enviava e-mail diretamente. Na conversa sobre a entrada do SMS, Helena pediu que a equipe deixasse espaço para WhatsApp no futuro. A questão era onde colocar o conhecimento sobre cada provedor.

## Opções consideradas

- Chamar o Twilio no próprio job, possibilidade afastada explicitamente por Rafael.
- Injetar um contrato comum e implementar cada meio de envio separadamente.

## Decisão

O job passa a delegar o envio a `CanalLembrete`. A interface inicial expunha `nome` e `enviar`. A aplicação resolvia um único canal configurado para todas as clínicas. A política de seleção mudou em 2023, quando o contrato ganhou `aceita`.

## Consequências

### Positivas

Em 2023 o time conseguiu acrescentar WhatsApp e a cadeia de fallback preservando o ponto de chamada do job. O diff da cadeia altera a fábrica e os canais, sem alterar o job.

### Negativas

Mudar o contrato exige adaptar as implementações. Ao introduzir o aceite, o time também precisou alterar o canal de log e os canais então existentes.

## Evidências

- [Canal de arquitetura de 2020-03-10, 10h22–10h31](../../contexto/slack/arquitetura.md#L55-L61).
- [`850b301`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/850b301b9730bc3157ab30506e9cbb5809d42bc2) altera [`app/Jobs/EnviarLembreteAgendamento.php`](../../app/Jobs/EnviarLembreteAgendamento.php) e cria [`app/Lembretes/CanalLembrete.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/850b301b9730bc3157ab30506e9cbb5809d42bc2/app/Lembretes/CanalLembrete.php).
- [Retrospectiva da equipe em 12/09/2023](../../contexto/slack/geral.md#L85-L92) e [`16d93d2`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/16d93d2f5ca9cd398f70e06a17c8811a35c29fab) permitem comparar o contrato original com [`app/Lembretes/CanalLembrete.php`](../../app/Lembretes/CanalLembrete.php) e [`app/Lembretes/FabricaDeCanais.php`](../../app/Lembretes/FabricaDeCanais.php).
