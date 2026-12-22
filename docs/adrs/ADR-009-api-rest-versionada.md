# ADR-009 — Expor uma API REST versionada na URL para o app

- **Status:** Accepted
- **Data:** 2021-02-17
- **amends:** [ADR-002](ADR-002-monolito-laravel-blade.md)
- **relates to:** [ADR-010](ADR-010-tokens-sanctum.md)

## Contexto

O paciente passaria a consultar horários, marcar, listar e cancelar consultas pelo app. A equipe não podia obrigar todos a atualizar uma versão distribuída pelas lojas. Instalações antigas poderiam durar meses.

## Opções consideradas

- Informar a versão em um cabeçalho.
- Colocar a versão na URL, visível no log e no roteamento, com uma base por versão no app.

O documento de 2019 menciona GraphQL como plano futuro. **Needs Input** — houve uma avaliação comparativa entre GraphQL e REST? A conversa preservada explica a forma de versionar, mas não registra essa comparação.

## Decisão

Abrir uma interface REST em `/api/v1` dentro do mesmo monólito que serve o painel. Em 17/02 a equipe definiu o contrato do app sem retirar as telas Blade. Por isso a API emenda o desenho inicial.

## Consequências

### Positivas

A URL identifica qual contrato atender. Em agosto de 2023, Beatriz confirmou que o app 3.0 continuava consumindo a v1.

### Negativas

Uma quebra de contrato exigiria manter a versão antiga até a atualização dos clientes. Trata-se de um compromisso declarado pela equipe. As rotas inspecionadas só expõem a v1.

## Evidências

- [Arquitetura de 2019, próximos passos](../ARQUITETURA.md) e [decisão de 2021-02-17](../../contexto/slack/arquitetura.md#L80-L93). Para a interface entregue prevalecem o acordo de 2021 e o código, posteriores ao plano.
- [`e75f608`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/e75f6080ff8b83a1ecdb9754a02260f4eaa3c467) coloca o login em [`routes/api.php`](../../routes/api.php). [`c1f87bc`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/c1f87bc663c37552fe840188153a5a9cd3dc9d40), [`5d1b376`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/5d1b376bcff091eec242a19917bb923bbaf79abc) e [`b267361`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/b2673615d8f79e10ff325c6a73d3fc7eaaf36fd3) acrescentam horários, agendamentos e cancelamento. [`app/Providers/RouteServiceProvider.php`](../../app/Providers/RouteServiceProvider.php) aplica o prefixo `api`.
- [Confirmação da v1 em agosto de 2023](../../contexto/slack/arquitetura.md#L154-L158).
