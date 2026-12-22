# ADR-006 — Processar lembretes em uma fila Redis com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **supersedes:** [ADR-004](ADR-004-envio-sincrono.md)
- **relates to:** [ADR-007](ADR-007-contrato-canal-lembrete.md)
- **relates to:** [ADR-011](ADR-011-infraestrutura-aws.md)

## Contexto

Uma rodada de quatorze minutos já ultrapassava o intervalo de dez. Impedir sobreposição resolveria parte da duplicação, mas pular rodadas continuaria atrasando os lembretes. O time separou a seleção de consultas do envio.

## Opções consideradas

- Usar apenas `withoutOverlapping`. O comando continuaria esperando o SMTP.
- Fila no banco. O polling e os locks recairiam sobre um Postgres já pressionado. Também se discutiu onde criar a tabela de jobs entre os schemas.
- Amazon SQS. Na época a empresa ainda não operava na AWS e não queria abrir a conta só para a fila.
- Redis na VPS e um worker dedicado. Era possível usar a fila do próprio Laravel.

## Decisão

Em 12/02, Rafael confirmou a fila Redis com worker dedicado. O comando `lembretes:enfileirar` seleciona os agendamentos e despacha um job por lembrete na fila `notificacoes`. O agendador ficou responsável por impedir a sobreposição, e uma chave em cache por agendamento passou a limitar despachos repetidos.

## Consequências

### Positivas

Em 17/02, Juliana mediu três segundos no enfileiramento. É o tempo de selecionar e despachar, sem incluir a entrega aos pacientes. Em 2022, o time conseguiu reprocessar jobs mantidos no Redis durante o incidente.

### Negativas

A operação passou a incluir Redis, supervisão do worker e reprocessamento de falhas. Em março de 2024 houve relatos de mensagens repetidas quando o worker interrompeu jobs e eles voltaram à fila.

## Evidências

- [Discussão de 11 e 12/02/2020 e retorno de 17/02](../../contexto/slack/arquitetura.md#L12-L44), especialmente 2020-02-12 às 10h25.
- [`e4cf1d5`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/e4cf1d529e4d30ee85d420fffeab644f8dae13a1) inclui Redis e worker em [`docker-compose.yml`](../../docker-compose.yml). [`2fb26b9`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d) cria [`app/Jobs/EnviarLembreteAgendamento.php`](../../app/Jobs/EnviarLembreteAgendamento.php). [`d79772d`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/d79772dcc23b7b2158cfb6e051cba7285b812311) altera [`app/Console/Kernel.php`](../../app/Console/Kernel.php) e [`8142e75`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/8142e75d0b2ee1555c2af49408d22b04ab9c85ae) ajusta [`app/Console/Commands/EnfileirarLembretes.php`](../../app/Console/Commands/EnfileirarLembretes.php).
- [Incidente de 2022](../postmortems/2022-04-12-deploy-travado.md) e [diagnóstico de março de 2024](../../contexto/slack/arquitetura.md#L162-L169).
