# ADR-003 — Isolar cada clínica em um schema

- **Status:** Superseded
- **Data:** 2019-04-02
- **depends on:** [ADR-001](ADR-001-postgresql.md)
- **superseded by:** [ADR-015](ADR-015-schema-unico-tenant-id.md)

## Contexto

Um erro de consulta poderia expor dados de saúde de uma clínica a outra. A orientação jurídica levada ao kickoff foi buscar o isolamento mais forte que o MVP comportasse. A ata registra como a equipe interpretou essa orientação.

## Opções consideradas

- Tabelas compartilhadas, cada uma com `clinica_id`. A equipe descartou a proposta porque uma consulta sem filtro poderia atravessar a fronteira entre clínicas.
- Um conjunto de tabelas por clínica em schemas separados no mesmo PostgreSQL.

## Decisão

Manter clínicas e usuários em `public`. Para os dados operacionais, usar o schema `clinica_<slug>` selecionado a partir do usuário autenticado. O middleware preparava a conexão antes de executar a consulta.

## Consequências

### Positivas

Com a conexão direcionada ao schema da clínica autenticada, uma consulta sem o filtro de clínica ainda ficava restrita às tabelas daquele schema.

### Negativas

Cada entrada de cliente exigia preparar um schema. Cada mudança de estrutura repetia a migration. Em 12/04/2022, a aplicação atualizada encontrou tabelas de versões diferentes durante cerca de cinco horas e meia, com erros 500.

## Evidências

- [Ata de 2019-04-02, seção 3](../../contexto/atas/2019-04-02-kickoff-tecnico.md) e [arquitetura original](../ARQUITETURA.md).
- [`7a4da6a`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/7a4da6ad5a62eb8a38caf923518d32ca734cfd84) inclui [`app/Http/Middleware/DefinirSchemaTenant.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/7a4da6ad5a62eb8a38caf923518d32ca734cfd84/app/Http/Middleware/DefinirSchemaTenant.php) e [`app/Tenancy/GerenciadorSchemas.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/7a4da6ad5a62eb8a38caf923518d32ca734cfd84/app/Tenancy/GerenciadorSchemas.php). [`797ec44`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/797ec444b306458bb6173a1cbd97143ba98c6a5b) acrescenta [`app/Console/Commands/TenantsMigrate.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/797ec444b306458bb6173a1cbd97143ba98c6a5b/app/Console/Commands/TenantsMigrate.php).
- [Postmortem de abril de 2022](../postmortems/2022-04-12-deploy-travado.md) e [`827b1b7`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/827b1b71a4f067c7df7db0d2d6683b90d9a07422), que remove o modelo antigo.
