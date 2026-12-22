# ADR-005 — Integrar o tratamento de exceções ao Sentry

- **Status:** Accepted
- **Data:** 2019-09-10

## Contexto

Em 10/09/2019, uma mudança no tratamento global de exceções acrescentou uma integração externa ao registro já feito pelo Laravel. A mensagem do commit se resume ao nome do serviço. A data é a da primeira implementação encontrada.

## Opções consideradas

A fonte mostra Sentry junto do tratamento do framework. **Needs Input** — quais alternativas foram examinadas e qual problema motivou a escolha desse fornecedor?

## Decisão

Encaminhar exceções reportáveis ao Sentry pela integração do Laravel. No código atual, o handler registra a captura de exceções não tratadas e a configuração obtém o destino do ambiente.

## Consequências

### Positivas

Há um resultado documentado. Em 12/04/2022, o Sentry agrupou os erros de coluna ausente e alertou a equipe dois minutos depois do início das migrations. Esse incidente demonstra uso posterior, sem explicar uma decisão de 2019.

### Negativas

O envio passou a depender da integração e de configuração externa. **Needs Input** — quais custos ou restrições a equipe registrou ao contratar ou operar o serviço?

## Evidências

- [`2bc64ae`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/2bc64ae064287f55df5d36950b667cfa4c472758), de 2019-09-10, modifica [`app/Exceptions/Handler.php`](../../app/Exceptions/Handler.php), [`composer.json`](../../composer.json) e [`config/sentry.php`](../../config/sentry.php). [`4e03756`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/4e03756aaef1151205a80cb854ceeb0b8fbffeeb) atualiza o SDK em 2024.
- [Postmortem, linha do tempo e avaliação do que funcionou](../postmortems/2022-04-12-deploy-travado.md).
