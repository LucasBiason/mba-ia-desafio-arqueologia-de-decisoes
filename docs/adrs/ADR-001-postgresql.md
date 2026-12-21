# ADR-001 — Usar PostgreSQL como banco principal

- **Status:** Accepted
- **Data:** 2019-04-01
- **relates to:** [ADR-003](ADR-003-schema-por-clinica.md)
- **relates to:** [ADR-011](ADR-011-infraestrutura-aws.md)

## Contexto

O primeiro commit já traz o banco que sustenta a agenda. Na reunião de abertura, no dia seguinte, a ata só diz que Rafael já o havia configurado. A data acima é a primeira adoção verificável no código.

## Opções consideradas

A única opção documentada é PostgreSQL. **Needs Input** — que outros bancos foram avaliados, se houve comparação?

## Decisão

A aplicação usa PostgreSQL como armazenamento relacional principal. **Needs Input** — por que o time escolheu esse banco? A discussão sobre schemas veio registrada à parte e não demonstra a motivação original.

## Consequências

### Positivas

A equipe pôde usar schemas no mesmo banco para o isolamento inicial das clínicas. Essa utilização aparece na arquitetura de 2019 e no gerenciador de schemas.

### Negativas

O projeto passou a exigir suporte a PostgreSQL no ambiente PHP. A imagem atual instala os módulos `pdo_pgsql` e `pgsql`. **Needs Input** — houve alguma desvantagem registrada na comparação original?

## Evidências

- [`c5c258b`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/c5c258bd3a316b8e48b29a39dea2534a5dbe3a39), de 2019-04-01, já define `pgsql` em [`config/database.php`](../../config/database.php) e inclui o serviço PostgreSQL em [`docker-compose.yml`](../../docker-compose.yml).
- A [ata de 02/04, seção 2](../../contexto/atas/2019-04-02-kickoff-tecnico.md) confirma o banco configurado. [Arquitetura de 2019](../ARQUITETURA.md) e [`7a4da6a`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/7a4da6ad5a62eb8a38caf923518d32ca734cfd84) mostram o uso de schemas.
- [`docker/Dockerfile`](../../docker/Dockerfile) confirma as extensões da imagem atual.
