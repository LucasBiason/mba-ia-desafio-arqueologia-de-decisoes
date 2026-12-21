# ADR-010 — Autenticar o paciente do app com tokens do Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **depends on:** [ADR-009](ADR-009-api-rest-versionada.md)
- **relates to:** [ADR-015](ADR-015-schema-unico-tenant-id.md)

## Contexto

Se o paciente perdesse o celular ou a clínica bloqueasse o acesso, a equipe queria conseguir invalidar o token. O login do app também precisava distinguir a clínica e identificar o dispositivo.

## Opções consideradas

- JWT sem estado, com a biblioteca sugerida por Beatriz. Para revogar, discutiram lista de bloqueio em cache ou tokens curtos com renovação.
- Token opaco persistido pelo Laravel Sanctum. A revogação poderia ser feita removendo o registro, com uma integração mantida pelo próprio ecossistema Laravel.

## Decisão

Usar Sanctum na v1, com emissão de token nomeado pelo dispositivo. O login recebe o identificador textual da clínica. Nas requisições protegidas atuais, o middleware identifica a clínica pelo paciente autenticado. A exigência antiga do cabeçalho de clínica saiu do fluxo.

## Consequências

### Positivas

A equipe ganhou um registro revogável por token sem construir o mecanismo de bloqueio de JWT que discutiu. O token pode identificar o cliente sem reapresentar a senha a cada chamada.

### Negativas

A validação depende de estado no banco. A expressão “um token por dispositivo” descreve a intenção. O login emite um novo token e a migration dá unicidade ao token, não ao par paciente e dispositivo. **Needs Input** — qual rotina revoga os tokens anteriores? A v1 não expõe uma rota para isso.

## Evidências

- [Debate de 2021-02-17 e complemento de 18/02](../../contexto/slack/arquitetura.md#L88-L95).
- [`4381c6b`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/4381c6bdf5612e4cd1f7d14a301e9133456816bc) instala Sanctum. [`e75f608`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/e75f6080ff8b83a1ecdb9754a02260f4eaa3c467) introduz [`app/Http/Controllers/Api/V1/AuthController.php`](../../app/Http/Controllers/Api/V1/AuthController.php). Veja também [`database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`](../../database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php) e [`app/Models/Paciente.php`](../../app/Models/Paciente.php).
- [`9356b12`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/9356b121db7b7a40b395f9a8108f1ccced9e6bb0) troca a identificação por cabeçalho pela do dono do token em [`routes/api.php`](../../routes/api.php). [`tests/Feature/Tenancy/IdentificarTenantTest.php`](../../tests/Feature/Tenancy/IdentificarTenantTest.php) especifica o comportamento esperado.
