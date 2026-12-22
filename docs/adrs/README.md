# Decisões de arquitetura do Horalis

Três mudanças ajudam a explicar como o Horalis atende uma consulta. A API precisou continuar funcionando em celulares com versões antigas do app. A agenda passou a separar clínicas por linha depois de um deploy de cinco horas e meia. Já o lembrete saiu de um comando que enviava e-mail para uma fila que escolhe o canal conforme o aceite do paciente.

Para entender o sistema em funcionamento, abra o [HLD](../HLD.md). Para investigar uma mudança, escolha a decisão abaixo e siga seus vínculos até as fontes.

## Linha do tempo

A data indica a escolha documentada. Quando faltou ata ou conversa da decisão, o registro identifica um marco verificável e explicita a lacuna. Na ADR-011, 07/06/2021 é a data do primeiro anúncio explícito da migração para a AWS. A implantação terminou em 04/06/2021 e o dia da escolha permanece **Needs Input**. *Accepted* indica uma escolha adotada sem substituição encontrada. *Superseded* identifica uma escolha substituída. Uma emenda preserva a parte ainda em uso. **Needs Input** assinala a pergunta sem resposta no acervo.

| ADR | Data | Decisão | Status |
| --- | --- | --- | --- |
| ADR-001 | 2019-04-01 | [Usar PostgreSQL como banco principal](ADR-001-postgresql.md) | Accepted |
| ADR-002 | 2019-04-02 | [Construir o painel no monólito Laravel com Blade](ADR-002-monolito-laravel-blade.md) | Accepted |
| ADR-003 | 2019-04-02 | [Isolar cada clínica em um schema](ADR-003-schema-por-clinica.md) | Superseded |
| ADR-004 | 2019-06-03 | [Enviar lembretes dentro do comando agendado](ADR-004-envio-sincrono.md) | Superseded |
| ADR-005 | 2019-09-10 | [Integrar o tratamento de exceções ao Sentry](ADR-005-captura-de-excecoes-sentry.md) | Accepted |
| ADR-006 | 2020-02-12 | [Processar lembretes em uma fila Redis com worker dedicado](ADR-006-fila-redis-worker.md) | Accepted |
| ADR-007 | 2020-03-10 | [Separar o job dos provedores com CanalLembrete](ADR-007-contrato-canal-lembrete.md) | Accepted |
| ADR-008 | 2020-03-10 | [Usar o Twilio para enviar lembretes por SMS](ADR-008-sms-twilio.md) | Accepted |
| ADR-009 | 2021-02-17 | [Expor uma API REST versionada na URL para o app](ADR-009-api-rest-versionada.md) | Accepted |
| ADR-010 | 2021-02-17 | [Autenticar o paciente do app com tokens do Sanctum](ADR-010-tokens-sanctum.md) | Accepted |
| ADR-011 | 2021-06-07 | [Transferir a operação da VPS para a AWS](ADR-011-infraestrutura-aws.md) | Accepted |
| ADR-012 | 2021-08-10 | [Compartilhar anexos via S3 com download temporário](ADR-012-anexos-s3.md) | Accepted |
| ADR-013 | 2021-08-10 | [Compartilhar sessões do painel pelo Redis](ADR-013-sessoes-redis.md) | Accepted |
| ADR-014 | 2022-05-04 | [Criptografar CPF e notas clínicas preservando a busca por CPF](ADR-014-criptografia-de-campos.md) | Accepted |
| ADR-015 | 2022-05-20 | [Unificar as tabelas com tenant_id e escopo global](ADR-015-schema-unico-tenant-id.md) | Accepted |
| ADR-016 | 2023-09-12 | [Priorizar WhatsApp com aceite e recorrer ao SMS](ADR-016-whatsapp-com-fallback-sms.md) | Accepted |

## Relações

Leia da origem da seta para o destino. Por exemplo, a ADR-015 substitui a ADR-003 e depende da ADR-014. Uma linha pontilhada indica contexto comum. Cada par aparece uma só vez, mesmo quando os dois registros se referenciam.

```mermaid
flowchart TB
    D001["001 · PostgreSQL"]
    D002["002 · Laravel e Blade"]
    D003["003 · Schemas por clínica"]
    D004["004 · Envio síncrono"]
    D005["005 · Sentry"]
    D006["006 · Fila Redis"]
    D007["007 · CanalLembrete"]
    D008["008 · SMS pelo Twilio"]
    D009["009 · API REST v1"]
    D010["010 · Sanctum"]
    D011["011 · Migração para AWS"]
    D012["012 · Anexos no S3"]
    D013["013 · Sessões no Redis"]
    D014["014 · Criptografia de campos"]
    D015["015 · Schema único"]
    D016["016 · WhatsApp e fallback"]
    D016 -->|amends| D008
    D016 -->|amends| D007
    D015 -->|supersedes| D003
    D015 -.->|relates to| D010
    D015 -->|depends on| D014
    D013 -.->|relates to| D012
    D013 -.->|relates to| D011
    D012 -.->|relates to| D011
    D011 -.->|relates to| D006
    D011 -.->|relates to| D001
    D010 -->|depends on| D009
    D009 -->|amends| D002
    D008 -->|depends on| D007
    D007 -.->|relates to| D006
    D006 -->|supersedes| D004
    D003 -->|depends on| D001

    classDef anterior fill:#f7e8cb,stroke:#874d00,color:#4a2b03
    class D003,D004 anterior
```

O Sentry aparece isolado porque a integração já existia quando detectou o incidente de 2022. O alerta ajuda a explicar o que aconteceu, mas a escolha do modelo de isolamento não dependia daquele fornecedor.

## O que ficou fora

Para cada candidato, três perguntas orientaram a seleção dos registros. **Estrutural** — muda como o sistema é construído, integrado ou operado? **Evidente** — quem trabalhar aqui depois precisará recuperar o motivo para compreender a arquitetura? **Estável** — há um compromisso duradouro, para além de um teste ou ajuste pontual?

| Candidato e evidência | Estrutural | Evidente | Estável | Por que ficou fora |
| --- | --- | --- | --- | --- |
| Prefixos de branch, [14/07/2021](../../contexto/slack/arquitetura.md#L108-L111) | Não | Não | Não | A própria equipe relata uso irregular. O nome de uma branch não modifica o sistema. |
| O incidente de 12/04/2022, [`a3612e0`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/a3612e0b662771e0880f23e6272387591b1ef243) | Não | Sim | Não | O evento merece o [postmortem](../postmortems/2022-04-12-deploy-travado.md). A resposta estrutural foi a [mudança do isolamento](ADR-015-schema-unico-tenant-id.md). |
| Lembretes três horas adiantados, [`81c9949`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/81c99499d36a0cbb4dc1c738d5670afddbe0ec27) e [relato de 08/11/2022](../../contexto/slack/geral.md#L25-L42) | Não | Sim | Sim | A correção recuperou a regra de horário local na consulta. O teste de regressão preserva esse comportamento sem criar outra estratégia de envio. |
| Substituição do formatador e aplicação do Pint, [`d179407`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/d1794073071cb7cb398a449f7e4a3a5e6151d563) e [`97ab0bf`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/97ab0bf1e98e3c4afc095bd5b347f9744e8947cf) | Não | Não | Sim | A quantidade de arquivos mudou o esforço de integração, mas o padrão de formatação não alterou as fronteiras da aplicação. |
| Scout e Meilisearch, [`a08461f`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/a08461fc0cb50af41cc54b34c174871369376799), [`0494bd3`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/0494bd3dd45e5b63bbc1907479ce7c6f4a39c626) e [`8629f57`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/8629f57bfac93805951caaa655e00a959f5058b8) | Sim | Sim | Não | A [conversa de maio e junho de 2023](../../contexto/slack/geral.md#L65-L81) define um teste com prazo. O ganho pequeno e o custo do índice pesaram contra a continuidade. [`a9de541`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/a9de541185860b5e164fdb14b2c329185673d6e7), [`307e564`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/307e5646c83b09b9c5473f5ad69b03268945080b) e [`c99efbb`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/c99efbbac1a1724a64b197d73d141070b8cf849b) desfazem o experimento. |
| Tempo limite, tentativas e intervalos do job, [`83763e2`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/83763e2beb4958222488dd3b5d155b52557f7e02) e [diagnóstico de março de 2024](../../contexto/slack/arquitetura.md#L162-L169) | Não | Sim | Não | São parâmetros ajustáveis do worker e do job. O incidente não mudou a fila nem a forma de entrega escolhida. |
| Extração de Disponibilidade, [`e3b2252`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/e3b22522a2d372e212768e44a73b79c11eb419ce) e [`8cd4f7d`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/8cd4f7d229c8e4a459e66ae8e84114a991e2b167) | Não | Sim | Sim | O painel e a API passam a usar uma classe PHP interna. O nome “serviço” no commit não cria um novo processo ou contrato de rede. |
| Substituição do simulador S3 local, [`23ac85a`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c), 08/07/2025 | Não | Sim | Sim | O Compose passou de MinIO a S3Mock, criando o bucket na inicialização e retirando o serviço auxiliar e o volume nomeado de anexos. A troca alterou a operação local. O contrato S3 e as URLs pré-assinadas da [ADR-012](ADR-012-anexos-s3.md) permaneceram no código. As fontes não comprovam equivalência completa entre os simuladores. |
| Tags fixas das imagens, [`989d7cc`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/989d7ccb94f1387756a408cabbe15e375c6a987f) | Não | Não | Não | O Compose fixa versões. A troca das tags de desenvolvimento não introduz outra fronteira na arquitetura. |

O plano de GraphQL e de separar a agenda, em [Próximos passos de 2019](../ARQUITETURA.md), também não basta para registrar uma decisão tomada. A [API entregue](ADR-009-api-rest-versionada.md) é REST. A [disponibilidade](../../app/Agenda/Disponibilidade.php) continua no mesmo código PHP.

### Candidato arquitetural fora da seleção

Em 15/06/2021, o commit [`d93c79b`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/d93c79ba68e899bda630e253308c6f2448b2a726) acrescentou ao Compose o serviço `scheduler`, com `php artisan schedule:work`. O [documento de 2019](../ARQUITETURA.md) já descrevia o cron do servidor acionando a agenda. A decisão sobre o worker e a fila aparece na [ADR-006](ADR-006-fila-redis-worker.md), em fevereiro de 2020. A separação do processo de agendamento em 2021 é uma mudança distinta.

| Candidato | Estrutural | Evidente | Estável | Classificação |
| --- | --- | --- | --- | --- |
| Scheduler em container dedicado | Sim, no ambiente de desenvolvimento | Sim | Sim | Candidato a ADR. O commit comprova a mudança de topologia, o [Compose atual](../../docker-compose.yml) confirma a permanência e o [HLD](../HLD.md) explica a responsabilidade do processo. |

**Needs Input** — quais alternativas foram discutidas, o que motivou a separação e quando o processo passou a operar em produção, se isso ocorreu? O commit registra apenas a implementação no ambiente de desenvolvimento.

O limite de 16 registros levou à priorização das escolhas que alteraram a arquitetura do produto, o comportamento da aplicação ou integrações com evidência de uso em operação. A fila dedicada, o armazenamento e o Sentry têm consequências documentadas nos rastros. O scheduler permanece explícito neste inventário e no HLD como candidato válido dentro do seu escopo comprovado.
