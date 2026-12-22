# ADR-012 — Compartilhar anexos via S3 com download temporário

- **Status:** Accepted
- **Data:** 2021-08-10
- **relates to:** [ADR-011](ADR-011-infraestrutura-aws.md)
- **relates to:** [ADR-013](ADR-013-sessoes-redis.md)

## Contexto

Na manhã seguinte à entrada da segunda instância, a recepção relatou que um exame aparecia e sumia. O upload gravava no disco de uma máquina. Quando o balanceador levava o download para a outra, a resposta era 404.

## Opções consideradas

A equipe retirou a segunda instância temporariamente. A solução registrada para voltar a operar com duas foi o S3. **Needs Input** — houve avaliação de outra forma de compartilhar os anexos?

## Decisão

Gravar anexos em um bucket S3 privado. O painel localiza o anexo da clínica e redireciona o navegador para uma URL pré-assinada, com validade de dez minutos no código. O pedido do arquivo segue diretamente para o armazenamento.

## Consequências

### Positivas

Em 18/08, Marcos testou o envio e o download alternando instâncias e confirmou que funcionava. A URL temporária permite baixar o arquivo sem abrir o bucket ao público.

### Negativas

A migração exigiu copiar cerca de 41 mil arquivos, atualizar caminhos e conferir as contagens antes de apagar as cópias locais. O link de download tem prazo limitado.

## Evidências

- [Diagnóstico e decisão de 2021-08-10, seguidos da conferência de 18 e 19/08](../../contexto/slack/arquitetura.md#L113-L134).
- [`33e9bfb`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/33e9bfbf232e493b626f3cb807611058848d71d4) mostra o upload original. [`72295a3`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/72295a38d27795c98bbb8ef6b4d4945ca217c90e) inclui a dependência de S3. [`1eec607`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/1eec607b7224b31120340e53d9a06d750b6213fa) implementa [`app/Anexos/ArmazenamentoAnexos.php`](../../app/Anexos/ArmazenamentoAnexos.php) e o redirecionamento em [`app/Http/Controllers/AnexoController.php`](../../app/Http/Controllers/AnexoController.php).
- [`220dd2e`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/220dd2ef651ee0203c975ffa143af1b53adb5748) cria [`app/Console/Commands/MigrarAnexosParaS3.php`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/220dd2ef651ee0203c975ffa143af1b53adb5748/app/Console/Commands/MigrarAnexosParaS3.php). [`d7a7363`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/d7a7363703c26481dc6652e7f883da19e99aa850) remove o comando de transferência.
