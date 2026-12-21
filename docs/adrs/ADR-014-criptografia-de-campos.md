# ADR-014 — Criptografar CPF e notas clínicas preservando a busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **relates to:** [ADR-015](ADR-015-schema-unico-tenant-id.md)

## Contexto

Com os dados das clínicas na mesma tabela, uma pessoa com acesso direto ao banco poderia ler CPF e notas clínicas. A DPO explicou que a proteção do disco não resolve essa leitura. Ao mesmo tempo a recepção precisava localizar pacientes por CPF.

## Opções consideradas

- Confiar só na criptografia de disco. A DPO explicou que ela cobre outra ameaça.
- Unificar primeiro e criptografar depois, ou fazer tudo junto. A DPO descartou essas sequências.
- Cifrar os dois campos na aplicação e manter uma impressão do CPF calculada com chave própria para comparação exata.

## Decisão

Em 04/05 Rafael aceitou por escrito a orientação recebida em 03/05. Antes da unificação, a aplicação deveria criptografar `pacientes.cpf` e `agendamentos.notas_clinicas`, inclusive nos registros antigos. O código usa o cast `encrypted` nos dois modelos. Para a busca, calcula `cpf_hash` com HMAC-SHA256 sobre os dígitos do CPF.

## Consequências

### Positivas

Uma leitura direta das colunas encontra os valores cifrados. A recepção mantém a consulta por igualdade, mesmo quando informa o CPF com pontuação diferente.

### Negativas

Comparar diretamente o CPF cifrado deixou de servir para a busca. A equipe precisou manter coluna e chave próprias para o hash e converter os registros anteriores em cada schema. **Needs Input** — onde está a confirmação de que a conversão terminou em todos eles? A ata de 20/05 registra essa checagem ainda pendente.

## Evidências

- [E-mail da DPO de 03/05 e resposta de Rafael em 2022-05-04 às 09h15](../../contexto/emails/2022-05-03-dpo-criptografia.md) e [ata de 20/05, condição para a migração](../../contexto/atas/2022-05-20-reuniao-tenancy.md).
- [`1be1d22`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/1be1d2263713a962e87f4fadc2d13e584cc94b6c) introduz os casts em [`app/Models/Paciente.php`](../../app/Models/Paciente.php) e [`app/Models/Agendamento.php`](../../app/Models/Agendamento.php). [`98ff77d`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/98ff77d5258c648f8b977eb64405bfd9fa09739f) acrescenta [`app/Criptografia/HashCpf.php`](../../app/Criptografia/HashCpf.php) e a busca em [`app/Http/Controllers/PacienteController.php`](../../app/Http/Controllers/PacienteController.php).
- [`1896d92`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/1896d92d18c9b63f4c8b6fec23fa66b33cc26f59) inclui [`app/Console/Commands/CriptografarDadosPacientes.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/1896d92d18c9b63f4c8b6fec23fa66b33cc26f59/app/Console/Commands/CriptografarDadosPacientes.php). [`0b019de`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/0b019dedcf2340e775915175c5a0a1acc6f916c3) traz testes. Veja [`tests/Feature/CriptografiaTest.php`](../../tests/Feature/CriptografiaTest.php) e [`tests/Unit/HashCpfTest.php`](../../tests/Unit/HashCpfTest.php).
