# ADR-004 — Enviar lembretes dentro do comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **superseded by:** [ADR-006](ADR-006-fila-redis-worker.md)

## Contexto

As três clínicas do MVP precisavam lembrar os pacientes dos atendimentos por e-mail. Em 03/06, Juliana informou que o comando estava pronto e Rafael confirmou a execução síncrona para aquele volume.

## Opções consideradas

O registro da época descreve apenas o envio direto no comando. **Needs Input** — houve outra forma de execução em discussão antes de junho de 2019? As opções de fila estão documentadas só em 2020.

## Decisão

Rodar `lembretes:enviar` a cada dez minutos. O próprio processo percorria as clínicas, selecionava agendamentos das próximas 24 horas, chamava o envio por e-mail e gravava a marca de envio após a chamada.

## Consequências

### Positivas

A primeira versão completava o trabalho em cerca de vinte segundos para três clínicas, segundo a lembrança de Juliana em fevereiro de 2020.

### Negativas

O comando esperava uma operação SMTP por mensagem. Quando uma execução chegou a quatorze minutos, a seguinte começou antes do fim e ambas processaram os mesmos agendamentos. Uma clínica relatou mensagens em duplicidade ou triplicidade.

## Evidências

- [Ata inicial, seções 1 e 2](../../contexto/atas/2019-04-02-kickoff-tecnico.md), [conversa de 2019-06-03](../../contexto/slack/arquitetura.md#L7-L8) e [diagnóstico de 11/02/2020](../../contexto/slack/arquitetura.md#L12-L18).
- [`2187466`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/2187466d07265a1f018c23af82235832e0d99297), de 04/06/2019, contém [`app/Console/Commands/EnviarLembretes.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/2187466d07265a1f018c23af82235832e0d99297/app/Console/Commands/EnviarLembretes.php) e a agenda em [`app/Console/Kernel.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/2187466d07265a1f018c23af82235832e0d99297/app/Console/Kernel.php). [`d79772d`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/d79772dcc23b7b2158cfb6e051cba7285b812311) remove o comando síncrono.
