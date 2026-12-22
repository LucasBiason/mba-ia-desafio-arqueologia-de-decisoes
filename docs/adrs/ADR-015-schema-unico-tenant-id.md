# ADR-015 — Unificar as tabelas com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **supersedes:** [ADR-003](ADR-003-schema-por-clinica.md)
- **depends on:** [ADR-014](ADR-014-criptografia-de-campos.md)
- **relates to:** [ADR-010](ADR-010-tokens-sanctum.md)

## Contexto

No deploy de 12/04/2022, o código que lia `convenio` entrou antes da coluna. A migration percorreu 380 schemas entre 10h12 e 15h44. Cada clínica voltou a funcionar quando chegou sua vez. A equipe precisava eliminar a repetição por clínica e a janela com estruturas diferentes.

## Opções consideradas

1. Paralelizar as migrations. O protótipo com oito processos indicava cerca de cinquenta minutos, ainda com estado misto e pressão sobre o banco.
2. Reservar um banco por clínica. O mesmo trabalho se repetiria, agora com mais conexões e custo de gestão.
3. Usar Row Level Security no PostgreSQL. Variáveis de sessão em conexões reaproveitadas e a pouca experiência com as políticas pesaram contra.
4. Compartilhar tabelas, identificar as linhas por `tenant_id` e aplicar o filtro na camada de dados da aplicação.

## Decisão

A reunião de 20/05 escolheu a quarta opção, condicionada à criptografia dos campos e à conversão dos registros existentes. As tabelas operacionais passaram para `public`. O middleware identifica a clínica, o contexto guarda a identidade e a trait registra o escopo global do Eloquent.

### Por que as versões divergem

Em outubro de 2023 Helena atribuiu a unificação à economia no RDS. Thiago confirmou que a conta caiu. A ata de maio de 2022 já previa essa possibilidade como efeito colateral e a excluía expressamente dos motivos. A ata de maio de 2022 sustenta a motivação adotada aqui: **o problema do deploy**. A ata contemporânea compara as quatro opções segundo esse problema, e o postmortem anterior já pedia rever o isolamento. O comentário de 2023 documenta um efeito observado depois.

Há ainda uma diferença entre plano e execução. A ata prevê `tenant_id` nos jobs. O diff de [`827b1b7`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/827b1b71a4f067c7df7db0d2d6683b90d9a07422) retira esse parâmetro do job de lembrete. No código atual, o comando filtra por clínica e despacha apenas o ID do agendamento. O worker lê a clínica pela relação do registro.

## Consequências

### Positivas

Cada mudança de tabela passa a valer para todas as clínicas numa só migration. Em 27/06 a equipe comunicou que as contagens conferiam após a janela de migração. A contagem de linhas por si só não comprova a criptografia de cada valor.

### Negativas

Uma consulta fora do escopo pode cruzar clínicas. A equipe previu testes e revisão de acessos que contornam o filtro. A cópia também remapeou identificadores e deixou os tokens para trás, exigindo novo login no app.

## Evidências

- [`bc6e413`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/bc6e413514fbe570e658e48d6b2295613e058b49) introduz o convênio. [`a3612e0`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/a3612e0b662771e0880f23e6272387591b1ef243) registra o [postmortem](../postmortems/2022-04-12-deploy-travado.md). A [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md) documenta todas as opções, o motivo e a condição. Compare o [relato de 17/10/2023](../../contexto/slack/geral.md#L103-L105).
- [`396964c`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/396964c118618412a1348f5e32f91c7936a3d59d) implementa [`app/Tenancy/BelongsToTenant.php`](../../app/Tenancy/BelongsToTenant.php) e [`app/Tenancy/TenantScope.php`](../../app/Tenancy/TenantScope.php). [`e75b0d0`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/e75b0d0be105ca7bb80710b31dff58e9f4a14d43) cria [`app/Http/Middleware/IdentificarTenant.php`](../../app/Http/Middleware/IdentificarTenant.php). [`08fab1a`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/08fab1a32bdad056719035be7f9ff32346cc3092) move as tabelas e acrescenta [`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`](../../database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php).
- [`f60eb60`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/f60eb60863b5805ba133ad1a2eb58d95ac4f8961) mostra a cópia em [`app/Console/Commands/UnificarSchemas.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/f60eb60863b5805ba133ad1a2eb58d95ac4f8961/app/Console/Commands/UnificarSchemas.php). Veja [`f61f605`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/f61f6057e15d1fc064616766bfdc744c7a7e3e86), [`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`](../../tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php) e a [confirmação de 27/06](../../contexto/slack/arquitetura.md#L146-L148).
- [`827b1b7`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/827b1b71a4f067c7df7db0d2d6683b90d9a07422) remove o modelo anterior e muda [`app/Jobs/EnviarLembreteAgendamento.php`](../../app/Jobs/EnviarLembreteAgendamento.php). [`9356b12`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/9356b121db7b7a40b395f9a8108f1ccced9e6bb0) passa a identificar a clínica pelo dono do token.
