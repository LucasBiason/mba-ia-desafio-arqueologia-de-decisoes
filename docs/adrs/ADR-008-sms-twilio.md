# ADR-008 — Usar o Twilio para enviar lembretes por SMS

- **Status:** Accepted
- **Data:** 2020-03-10
- **depends on:** [ADR-007](ADR-007-contrato-canal-lembrete.md)
- **amended by:** [ADR-016](ADR-016-whatsapp-com-fallback-sms.md)

## Contexto

Seis clínicas relataram que pacientes não abriam os e-mails. Uma delas mediu 22% de faltas em fevereiro. A recepção precisava de um meio que os pacientes lessem a tempo.

## Opções consideradas

- Repetir o e-mail ou mudar seu horário. Helena assinalou que a barreira era a abertura da mensagem.
- Adotar WhatsApp já em 2020. Juliana apontou a burocracia do canal oficial naquele momento.
- Integrar SMS por um provedor. Rafael citou a API simples e a disponibilidade de número brasileiro no Twilio. **Needs Input** — houve comparação com outros fornecedores de SMS?

## Decisão

Implementar SMS via Twilio como um canal do contrato comum. O SMS virou o padrão de configuração em março de 2020. A prioridade mudou em 2023 e o Twilio continua como alternativa quando o paciente não autorizou o WhatsApp ou o envio por esse canal falha.

## Consequências

### Positivas

O time pôde iniciar o envio por SMS nas três parceiras em 16/03 sem depender da abertura de e-mail. A mesma integração mais tarde serviu de reserva ao WhatsApp.

### Negativas

Cada envio tem custo. Em 2023, Rafael relatou que os pacientes liam menos SMS do que mensagens de WhatsApp. A equipe não registrou no canal um valor exato por mensagem.

## Evidências

- [Discussão e implantação de 2020-03-10 a 16/03](../../contexto/slack/arquitetura.md#L46-L66).
- [`8aad430`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/8aad430050f5c92105c156df9f0f32b597241d66) introduz [`app/Lembretes/Canais/SmsTwilio.php`](../../app/Lembretes/Canais/SmsTwilio.php). Compare [`config/lembretes.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/8aad430050f5c92105c156df9f0f32b597241d66/config/lembretes.php) com [`config/lembretes.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/ecca671ee90ae556433cf8878f91fc705bf215a5/config/lembretes.php) em [`ecca671`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/ecca671ee90ae556433cf8878f91fc705bf215a5) para ver quando mudou o padrão.
- [Avaliação do SMS em 12/09/2023](../../contexto/slack/geral.md#L85-L97) e [`config/lembretes.php`](../../config/lembretes.php) para a prioridade atual.
