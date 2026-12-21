# ADR-013 — Compartilhar sessões do painel pelo Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **relates to:** [ADR-011](ADR-011-infraestrutura-aws.md)
- **relates to:** [ADR-012](ADR-012-anexos-s3.md)

## Contexto

A segunda instância expôs outro problema além dos anexos. Usuários perdiam a sessão ao trocar de máquina porque o arquivo de sessão ficava no servidor do login.

## Opções consideradas

Voltar para uma instância foi a contenção imediata. Para compartilhar o estado, o time escolheu o Redis do ElastiCache que já estava disponível. **Needs Input** — outra estratégia de sessão chegou a ser considerada?

## Decisão

Mover as sessões do painel para Redis. Em 10/08 Rafael indicou o uso da conexão existente. O commit de 17/08 também muda o padrão do cache para Redis, sem registrar uma motivação separada para o cache.

## Consequências

### Positivas

As instâncias passaram a acessar o mesmo armazenamento de sessão. Em 18/08, Thiago confirmou as sessões no Redis e o retorno das duas instâncias ao balanceador.

### Negativas

A sessão passou a depender da conexão com o Redis compartilhado. **Needs Input** — houve medição de impacto ou registro de perda de sessões durante a troca?

## Evidências

- [Arquitetura de 2019, autenticação](../ARQUITETURA.md) e [discussão de 2021-08-10, com confirmação em 18/08](../../contexto/slack/arquitetura.md#L113-L134).
- [`4e96d46`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/4e96d46f731cf5273a2774d0e6f9f52b987d6af6) troca os padrões em [`config/session.php`](../../config/session.php) e [`config/cache.php`](../../config/cache.php). [`config/database.php`](../../config/database.php) define as conexões Redis.
- [Postmortem de abril de 2022, contexto da infraestrutura](../postmortems/2022-04-12-deploy-travado.md), registra Redis para sessões e fila.
