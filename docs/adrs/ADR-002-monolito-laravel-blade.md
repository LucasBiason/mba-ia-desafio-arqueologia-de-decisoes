# ADR-002 — Construir o painel no monólito Laravel com Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **amended by:** [ADR-009](ADR-009-api-rest-versionada.md)

## Contexto

Duas pessoas tinham três meses para colocar a agenda nas mãos de três clínicas. A cobrança começaria em julho. O painel precisava sobretudo de formulários e listagens, e ambos os desenvolvedores já haviam entregue projetos em PHP com Laravel.

## Opções consideradas

- Um projeto Laravel, com as páginas renderizadas no servidor em Blade.
- Back-end em Node e SPA em React. A equipe não dominava a combinação e teria de aprender a stack e manter dois projetos dentro do mesmo prazo.

## Decisão

Manter o painel e as regras da agenda no mesmo monólito PHP/Laravel. O início do código em 01/04 antecede em um dia a ata que formaliza a escolha e explica o motivo. A data é a dessa reunião.

## Consequências

### Positivas

O time aproveitou a experiência existente e entregou o painel sem um projeto de front-end independente. Em 01/07, Rafael comunicou que as três parceiras já usavam o MVP.

### Negativas

As páginas Blade atendiam ao navegador. Quando surgiu o app, foi preciso abrir uma interface de dados própria dentro do monólito. A conversa de fevereiro de 2021 registra esse limite.

## Evidências

- [Kickoff de 2019-04-02, seções 1 e 2](../../contexto/atas/2019-04-02-kickoff-tecnico.md), com escopo, prazo e comparação de stacks.
- [`c5c258b`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/c5c258bd3a316b8e48b29a39dea2534a5dbe3a39) inicia o projeto, [`92b00f0`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/92b00f0e34422d1bbdec3530c7f7677bfaa929cc) retira o front-end do esqueleto e [`5a498bb`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/5a498bb8a93614db298546dc8c2f09429c493f38) inclui [`resources/views/layouts/painel.blade.php`](../../resources/views/layouts/painel.blade.php) e [`routes/web.php`](../../routes/web.php).
- [Canal de arquitetura](../../contexto/slack/arquitetura.md#L7-L10), 01/07/2019, e [conversa sobre o app](../../contexto/slack/arquitetura.md#L80-L87), 17/02/2021.
