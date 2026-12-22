# ADR-011 — Transferir a operação da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **relates to:** [ADR-001](ADR-001-postgresql.md)
- **relates to:** [ADR-006](ADR-006-fila-redis-worker.md)
- **relates to:** [ADR-012](ADR-012-anexos-s3.md)
- **relates to:** [ADR-013](ADR-013-sessoes-redis.md)

## Contexto

A arquitetura de 2019 reúne a aplicação, o banco e o cron em uma VPS. Em 07/06/2021, Rafael comunicou que a migração havia terminado na sexta anterior. Essa é a primeira confirmação explícita encontrada da nova hospedagem.

## Opções consideradas

A VPS é o estado anterior conhecido e a AWS é o destino confirmado. **Needs Input** — quais outros provedores ou formas de hospedagem foram avaliados? Não há registro de uma comparação.

## Decisão

Passar a operar a aplicação e o worker na AWS, com PostgreSQL em RDS e Redis em ElastiCache. **Needs Input** — em que dia a equipe fechou a escolha e qual motivo a determinou? A data do comunicado marca a evidência disponível. Uma alteração para suportar balanceador, por si só, não identifica fornecedor.

## Consequências

### Positivas

A equipe pôde reaproveitar o Redis gerenciado para compartilhar sessões quando passou a usar duas instâncias. O relato de agosto menciona expressamente esse reaproveitamento.

### Negativas

O limite de conexões do RDS aparece como restrição concreta na reunião de 2022. **Needs Input** — quais custos e dificuldades da própria migração foram medidos?

## Evidências

- [Arquitetura original](../ARQUITETURA.md), [comunicado de 2021-06-07](../../contexto/slack/arquitetura.md#L103-L107) e [uso de ElastiCache em agosto](../../contexto/slack/arquitetura.md#L121-L126).
- [`69b2887`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/69b2887b6af87ae28086a233c1d35914f7a477fa) ajusta [`app/Http/Middleware/TrustProxies.php`](../../app/Http/Middleware/TrustProxies.php) para o balanceador. [`cad4e26`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/cad4e262aea79e3908d6ed40c086e6c8707fd116) remove o antigo [`scripts/deploy.sh`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/48fa4b5607e100d644f0786655fdc05b77d9d986/scripts/deploy.sh). São indícios da transição, sem descrição da razão.
- [Postmortem, contexto da infraestrutura](../postmortems/2022-04-12-deploy-travado.md) confirma os serviços em 2022. A [ata de 20/05, opção b](../../contexto/atas/2022-05-20-reuniao-tenancy.md) registra o limite de conexões. A topologia de produção atual fica sem confirmação.
