# ADR-016 — Priorizar WhatsApp com aceite e recorrer ao SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **amends:** [ADR-007](ADR-007-contrato-canal-lembrete.md)
- **amends:** [ADR-008](ADR-008-sms-twilio.md)

## Contexto

O piloto de julho e agosto envolveu quarenta clínicas. No anúncio de setembro, Rafael relatou queda nas faltas de 18% para 11% nesse grupo. Ele apontou o custo por SMS e a menor leitura das mensagens como motivos para mudar a prioridade. O relato não estabelece o resultado fora do piloto.

## Opções consideradas

- Ficar apenas com SMS.
- Usar WhatsApp por um intermediário (BSP). A equipe consultou dois e apontou o custo adicional por mensagem e mais uma empresa com acesso a dados do paciente.
- Integrar diretamente a Cloud API da Meta, mantendo SMS para quem não autorizou o WhatsApp ou em caso de falha.

## Decisão

Em 12/09 a equipe anunciou WhatsApp como primeira tentativa em todas as clínicas. O canal requer telefone e `aceita_whatsapp`. A cadeia pula o canal inelegível ou tenta o seguinte se houver exceção. O SMS do Twilio continua disponível quando há telefone. A emenda acrescenta elegibilidade ao contrato e muda a ordem de envio. Os dois canais continuam atrás da mesma interface.

## Consequências

### Positivas

O job conserva um único ponto de envio. Sem aceite para WhatsApp, a cadeia ainda pode enviar por SMS. A integração direta usa um template aprovado e dispensa o intermediário avaliado.

### Negativas

O cadastro precisa guardar o aceite, o template exige aprovação e a operação conserva dois provedores. Se nenhum canal puder concluir o envio, a cadeia lança uma exceção. **Needs Input** — onde estão os dados brutos do piloto? O anúncio é a fonte dos percentuais.

## Evidências

- [Anúncio e discussão de 2023-09-12](../../contexto/slack/geral.md#L85-L100), incluindo as perguntas de Thiago sobre SMS e BSPs.
- [`174d1ba`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/174d1ba2171ab50deb1b0486cb7c47b5e2623919) introduz [`app/Lembretes/Canais/WhatsAppCloud.php`](../../app/Lembretes/Canais/WhatsAppCloud.php). [`e1dc55f`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/e1dc55ffc4ed867224f84cf2c1d29d423871706f) adiciona o aceite. [`16d93d2`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/16d93d2f5ca9cd398f70e06a17c8811a35c29fab) cria [`app/Lembretes/CanalComFallback.php`](../../app/Lembretes/CanalComFallback.php) e fixa a ordem em [`config/lembretes.php`](../../config/lembretes.php).
- [`0e38e8f`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/0e38e8f2ddfe90b42f1230dd6fed3175a4699a93) acrescenta testes. Veja [`tests/Unit/CanalComFallbackTest.php`](../../tests/Unit/CanalComFallbackTest.php) e [`tests/Feature/Lembretes/EnviarLembreteTest.php`](../../tests/Feature/Lembretes/EnviarLembreteTest.php). [`5b4aca3`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/5b4aca3d6165cd03e1c2420f945091cd2bd2686f) remove o antigo canal de e-mail.
