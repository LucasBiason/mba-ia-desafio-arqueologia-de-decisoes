# Conferência da entrega — Horalis

Este guia acompanha o fluxo de avaliação do enunciado. Ele indica onde localizar cada evidência e como repetir as verificações em um clone integral do fork.

A reconstrução documenta 16 decisões arquiteturais entre 2019 e 2023, identifica as escolhas que foram substituídas e descreve a arquitetura atual. A evidência inicial foi obtida em 22/12/2026 num clone remoto íntegro, na revisão `4ad90ab9a6056d57dd5446839e8908baf7e89624`. O histórico da base tem 163 commits, todos preservados. A revisão candidata tinha 167 commits. Os arquivos desta pasta são o registro de evidências da investigação, acrescentado posteriormente.

A lista interna de decisões e as janelas de datas do avaliador são privadas. A matriz abaixo apresenta evidências dos 26 critérios públicos. O resultado definitivo dos critérios que dependem dessa lista fica com o avaliador. A integração na `main` foi conferida em clone integral no commit `17b6c5cbbca3b16d25fe38e0757449a58ce2d23b`. A base é ancestral da versão integrada, a árvore preserva as áreas protegidas e os três C4 compilaram. O [registro pós-integração](provas/pos-integracao.txt) complementa a coleta inicial.

[Enunciado preservado na revisão original](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md)

## 1. Conferir histórico e limites da entrega

O clone remoto foi feito sem limite de profundidade e o checkout da revisão candidata estava limpo. A base é ancestral da candidata. A cópia da `main` do fork ainda apontava para a base durante esta verificação.

Na raiz de um clone completo:

```sh
git rev-parse --is-shallow-repository
git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main
git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
```

O primeiro comando deve responder `false`, o segundo deve terminar com código 0 e o terceiro deve produzir saída vazia. A mesma verificação foi feita com `HEAD` da candidata e passou.

A saída inclui os hashes integrais, a contagem dos commits, a ausência de diferenças nas áreas protegidas e a lista dos arquivos modificados. [Saída real da verificação Git](provas/historico.txt)

## 2. Conferir a cronologia e a numeração

A pasta `docs/adrs/` contém 16 ADRs diretamente no diretório. Os números percorrem 001 a 016 continuamente. Todas as datas são ISO (AAAA-MM-DD), em ordem crescente. São 14 registros Accepted e dois Superseded.

```sh
find docs/adrs -maxdepth 1 -name 'ADR-*.md' | sort
```

[Índice cronológico completo](../README.md) · [Resultado da verificação de numeração e datas](provas/checagem-estrutural.txt)

## 3. Verificar cada ADR

Foram verificados os status, as seções do MADR, a data citada, a existência dos hashes e os caminhos de evidência. A saída identifica uma fonte que sustenta a data de cada uma das 16 ADRs. A conferência encontrou 47 commits distintos citados nas ADRs, 56 caminhos de fonte e sete caminhos que já não existem no código atual, mas permanecem no histórico. Na ADR-011, o marco documental de 07/06/2021 foi distinguido da conclusão da migração em 04/06 e da data desconhecida da escolha. [Recorte dos rastros e commits](provas/revisao-de-evidencias.txt).

A ADR-001 exemplifica uma data apoiada no primeiro commit disponível. Sua motivação original está identificada como **Needs Input**. A ADR-015 exemplifica uma decisão com data, alternativas e motivo em ata de reunião.

![Registro da decisão em visualização local da documentação](imagens/leitura-ADR-015-schema-unico-tenant-id.png)

Para conferir os exemplos em terminal:

```sh
git cat-file -e c5c258b^{commit}
git show -s --format='%h %as %s' c5c258b
git log main --oneline -- app/Console/Commands/TenantsMigrate.php
```

O histórico do último arquivo traz sua introdução, evolução e remoção. O arquivo histórico continua sendo uma evidência válida da antiga estratégia de isolamento.

[ADR-001](../ADR-001-postgresql.md) · [ADR-015](../ADR-015-schema-unico-tenant-id.md) · [Resultado de todas as 16 ADRs](provas/checagem-estrutural.txt) · [Recortes de fonte e terminal](provas/recortes-de-fontes.txt)

## 4. Examinar o conteúdo e o ciclo de vida das decisões

A conferência pública usa o contexto histórico, o código e os vínculos recíprocos das ADRs. A matriz privada de decisões continua necessária para certificar a cobertura exata e eventuais casos indevidos.

### Substituições, condições e emendas

- A estratégia de schemas por clínica na ADR-003 foi substituída em 2022 pela ADR-015, após o incidente de 12 de abril. A reunião condicionou a escolha à proteção de dados da ADR-014. [ADR-003](../ADR-003-schema-por-clinica.md) · [ADR-015](../ADR-015-schema-unico-tenant-id.md) · [ADR-014](../ADR-014-criptografia-de-campos.md)
- O envio síncrono da ADR-004 foi substituído pela execução em fila da ADR-006. [ADR-004](../ADR-004-envio-sincrono.md) · [ADR-006](../ADR-006-fila-redis-worker.md)
- WhatsApp com aceite e fallback SMS, na ADR-016, emenda as escolhas do contrato de canal (ADR-007) e do provedor SMS (ADR-008). [ADR-016](../ADR-016-whatsapp-com-fallback-sms.md) · [ADR-007](../ADR-007-contrato-canal-lembrete.md) · [ADR-008](../ADR-008-sms-twilio.md)

### Confronto entre versões divergentes

O postmortem dá o intervalo do deploy de 10h12 a 15h44. A ata de 20/05/2022 discute alternativas para evitar o problema e registra a economia no RDS como efeito colateral. A conversa posterior de 17/10/2023 associa a mudança à economia. A motivação da ADR-015 segue a ata contemporânea e preserva o relato posterior como divergência.

A ata também previa transportar o identificador da clínica no payload dos jobs. O commit `827b1b7` retira esse parâmetro do construtor do job de lembrete. O código atual envia somente o ID do agendamento. Esta distinção mantém a decisão histórica e o estado implementado rastreáveis.

[Postmortem](../../postmortems/2022-04-12-deploy-travado.md#L11-L18) · [Ata](../../../contexto/atas/2022-05-20-reuniao-tenancy.md#L46-L62) · [Relato posterior](../../../contexto/slack/geral.md#L103-L105) · [Recortes de terminal](provas/recortes-de-fontes.txt)

### Lacunas explícitas

Onze ADRs contêm **Needs Input** (001, 004, 005, 008, 009, 010, 011, 012, 013, 014 e 016). Na ADR-001, por exemplo, o primeiro commit prova a adoção do PostgreSQL, enquanto a escolha entre alternativas e a sua motivação continuam sem fonte suficiente. Essa pergunta fica registrada para uma investigação posterior.

[ADR-001](../ADR-001-postgresql.md) · [Verificação das marcações](provas/checagem-estrutural.txt)

## 5. Conferir o índice e o grafo

A linha do tempo reproduz exatamente os 16 números, datas, títulos, status e links dos arquivos. São 32 vínculos direcionados nos metadados, que representam 16 pares de decisões. A comparação verificou que as 16 arestas do Mermaid correspondem aos 16 pares e que as substituições e emendas possuem referências recíprocas.

A renderização local foi feita a partir do próprio bloco Mermaid, com a execução offline. O renderizador encontrou 16 nós e 16 arestas. O índice integrado também foi aberto no GitHub. O renderizador exibiu os 16 nós e as relações, com controles para ampliar e navegar pelo grafo.

![Grafo de relações obtido do Markdown do índice](diagramas/relacoes.png)

Há nove candidatos rejeitados pela regra dos 3 Es. Cada entrada inclui evidência e análise de relevância estrutural, utilidade para entender a arquitetura e estabilidade. O experimento temporário com Scout e Meilisearch, por exemplo, foi revertido. Ele aparece na lista de descartes com as fontes de introdução, avaliação e retirada. A troca do simulador S3 em 2025 também foi examinada. O scheduler dedicado de 2021 ficou registrado separadamente como [candidato arquitetural fora da seleção](../README.md#candidato-arquitetural-fora-da-seleção), com seus três Es, escopo comprovado e lacunas.

[Índice e candidatos descartados](../README.md) · [Imagem vetorial do grafo](diagramas/relacoes.svg) · [Saída da renderização Mermaid](provas/mermaid.txt)

## 6. Ler o HLD em relação ao estado atual

O [HLD](../../HLD.md) cobre as dez seções exigidas e referencia as 14 ADRs vigentes. O cruzamento do Compose com os containers do C2 encontrou os mesmos sete serviços: nginx, app, worker, scheduler, postgres, redis e s3.

Três verificações concretas do estado atual são importantes:

- O campo `cpf` está em Paciente e `notas_clinicas` está em Agendamento. Os respectivos casts usam criptografia. [Paciente](../../../app/Models/Paciente.php) · [Agendamento](../../../app/Models/Agendamento.php)
- O listener da lista de espera registra a data do aviso e escreve um log. A fila do worker atende o envio dos lembretes de consulta. [Listener](../../../app/Listeners/AvisarListaEspera.php) · [Comando de lembretes](../../../app/Console/Commands/EnfileirarLembretes.php)
- O ambiente de desenvolvimento usa o simulador S3Mock no Compose atual. O antigo MinIO consta no histórico de 2021. [Compose](../../../docker-compose.yml) · [Comparação histórica](provas/recortes-de-fontes.txt)

A leitura também contou com a execução anterior do aplicativo legado em ambiente local com os dados de demonstração do próprio projeto. As telas abaixo ilustram o painel existente. As capturas são da revisão anterior à checagem de 22/12, `d8392b9`, que difere de `4ad90ab` somente no README. Elas registram a observação de 21/12 e não representam novos testes desta revisão.

| Tela | Comportamento observado |
| --- | --- |
| [Agenda](imagens/02-agenda.png) | Consultas de demonstração, status e ações da recepção. |
| [Novo agendamento](imagens/04-novo-agendamento.png) | Formulário de marcação aberto, sem cadastrar dados. |
| [Lista de espera](imagens/06-lista-de-espera.png) | A área de lista de espera estava acessível no painel. |

![Tela de agenda com dados demonstrativos do legado](imagens/02-agenda.png)

[Registro dos doze fluxos observados anteriormente](provas/observacao-do-legado.json) · [Recortes de comprovação de HEAD](provas/recortes-de-fontes.txt)

## 7. Compilar e interpretar C4

Os três níveis usam a biblioteca C4 do PlantUML. A checagem de sintaxe foi executada com o comando indicado no enunciado e devolveu código 0. Os arquivos foram renderizados também em PNG e SVG. Uma segunda execução após a inclusão das legendas dos três níveis confirmou novamente código 0. As imagens publicadas correspondem à revisão com legendas, identificada pelos hashes SHA-256 no registro de compilação.

```sh
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

| Nível | O que conferir | Fonte editável |
| --- | --- | --- |
| C1 — Contexto | Equipe da clínica, paciente, app do paciente e integrações externas. | [horalis-c1.puml](../../c4/horalis-c1.puml) |
| C2 — Containers | Os sete serviços do Compose, fluxos entre processos e tecnologia de cada relação. | [horalis-c2.puml](../../c4/horalis-c2.puml) |
| C3 — Componentes | Controllers, serviços, persistência, autenticação, eventos e integrações dentro da aplicação. | [horalis-c3.puml](../../c4/horalis-c3.puml) |

**C1 — Contexto**

![C1 do Horalis](diagramas/horalis-c1.png)

O C1 delimita a aplicação e as pessoas que a utilizam, assim como sistemas externos que ela utiliza em seus fluxos.

**C2 — Containers**

![C2 do Horalis](diagramas/horalis-c2.png)

O C2 distingue os processos web, scheduler, worker, banco, cache e armazenamento de objetos. As 17 relações têm rótulos de tecnologia/protocolo.

**C3 — Componentes**

![C3 do Horalis](diagramas/horalis-c3.png)

O C3 mostra as rotas, a autenticação, os modelos, as regras de agenda, os anexos e os eventos locais. O C2 mostra a fila e os processos que selecionam e enviam os lembretes.

[Saída de compilação](provas/plantuml.txt) · Imagens vetoriais para ampliar: [C1](diagramas/horalis-c1.svg), [C2](diagramas/horalis-c2.svg), [C3](diagramas/horalis-c3.svg).

## 8. Conferir o relato da investigação

O [README da raiz](../../../README.md) descreve o uso do Codex, a ordem de investigação, dois prompts adaptados em blocos de código, as correções e o roteiro de leitura.

Três hipóteses foram corrigidas a partir das fontes, incluindo a tabela das notas clínicas, o suposto aviso por job da lista de espera e o antigo MinIO. Os recortes de terminal permitem reproduzir cada correção. [Recortes de fonte](provas/recortes-de-fontes.txt)

---

## Matriz dos 26 critérios públicos

**Conferido** indica evidência objetiva observada ou verificável diretamente nos arquivos referenciados. **Revisão interna** indica evidência pública reunida cujo julgamento completo exige a lista privada. **Pós-integração** indica verificação realizada na primeira integração e que deve ser repetida sobre a revisão que será avaliada. As siglas C01–C26 numeram os itens na ordem do enunciado.

| ID | Critério | Evidência específica | Resultado da conferência |
| --- | --- | --- | --- |
| C01 | De 8 a 16 ADRs, nomes válidos, sequência e cronologia | 16, de 001 a 016, datas em ordem. [Saída](provas/checagem-estrutural.txt) | Conferido |
| C02 | Status, data ISO e seções MADR | 16 arquivos com metadados e as cinco partes do corpo exigidas. [Saída](provas/checagem-estrutural.txt) | Conferido |
| C03 | Uma decisão por ADR | Títulos e escopos das 16 decisões delimitados no índice. Agrupamentos da lista privada devem ser comparados pelo avaliador. [Índice](../README.md) | Revisão interna |
| C04 | Hashes e caminhos comprovados | 47 commits distintos das ADRs, 56 caminhos de fonte, sete preservados apenas no histórico. [Saída](provas/checagem-estrutural.txt) | Conferido |
| C05 | Data baseada na fonte e dentro da janela da decisão | Fonte datada encontrada para todas as 16 ADRs. A janela privada deve ser comparada. [Saída](provas/checagem-estrutural.txt) | Revisão interna |
| C06 | Cobertura de ao menos oito decisões da lista interna | 16 reconstruções rastreáveis. [Índice](../README.md) | Revisão interna |
| C07 | Exclusão dos casos que não justificam ADR | Oito candidatos examinados e rejeitados pelos 3 Es, com evidências. [Descartes](../README.md#o-que-ficou-fora) | Revisão interna |
| C08 | Relações suportadas, recíprocas e status Superseded | 32 relações, 16 pares, duas ADRs substituídas. A abrangência em relação à lista privada exige comparação. [Saída](provas/checagem-estrutural.txt) | Conferido na consistência, revisão interna da cobertura |
| C09 | Needs Input quando o motivo ou alternativas faltam | 11 ADRs sinalizam lacunas. [Exemplo](../ADR-001-postgresql.md) · [Saída](provas/checagem-estrutural.txt) | Revisão interna |
| C10 | Divergência documentada e fonte adotada justificada | A explicação do deploy e a economia no RDS constam da ADR-015. [Recortes](provas/recortes-de-fontes.txt) · [ADR](../ADR-015-schema-unico-tenant-id.md) | Conferido no caso documentado, revisão interna da cobertura |
| C11 | Índice integral, em ordem, número, título, status, data e link | 16 linhas comparadas com os metadados. [Saída](provas/checagem-estrutural.txt) | Conferido |
| C12 | Mermaid renderizável e grafo coerente | Render local com 16 nós, 16 arestas correspondentes aos metadados. [Saída](provas/mermaid.txt) · [Imagem](diagramas/relacoes.png) | Conferido localmente e no GitHub |
| C13 | Quatro ou mais descartes com evidência e regra 3 Es | Nove descartes explicados e um candidato arquitetural registrado à parte. [Índice](../README.md#o-que-ficou-fora) | Conferido |
| C14 | As dez seções do HLD | Dez seções identificadas. [HLD](../../HLD.md) | Conferido |
| C15 | HLD retrata HEAD sem omitir containers ou incluir obsoletos | Sete serviços no Compose, S3Mock atual, sem MinIO no retrato vigente. [Recortes](provas/recortes-de-fontes.txt) · [HLD](../../HLD.md) | Conferido nos componentes públicos, revisão interna do estado |
| C16 | Links para ADRs vigentes | As 14 ADRs Accepted aparecem no HLD. [Saída](provas/checagem-estrutural.txt) | Conferido |
| C17 | C1, C2 e C3 em PlantUML com biblioteca C4 | As três fontes com a biblioteca C4 correspondente. [C1](../../c4/horalis-c1.puml) · [C2](../../c4/horalis-c2.puml) · [C3](../../c4/horalis-c3.puml) | Conferido |
| C18 | `-checkonly` termina com código 0 | Execução real e imagens geradas. [Saída](provas/plantuml.txt) | Conferido |
| C19 | Pessoas e integrações, containers e componentes atuais | C1 contextual, C2 coincide com Compose e traz 17 relações com tecnologia, C3 detalha aplicação. [C1](diagramas/horalis-c1.png) · [C2](diagramas/horalis-c2.png) · [C3](diagramas/horalis-c3.png) | Conferido nos componentes públicos, revisão interna do estado |
| C20 | Ferramentas de IA e funções exercidas | README registra Codex, investigação e revisão independente. [README](../../../README.md) | Conferido |
| C21 | Sequência de investigação | Leitura de rastros, log, confronto com código, reconstrução, diagrama e validação. [README](../../../README.md) | Conferido |
| C22 | Dois prompts escritos/adaptados e apresentados | Dois recortes em blocos no README. [README](../../../README.md) | Conferido |
| C23 | Dois erros reais da IA com evidências e correção | Três hipóteses corrigidas, reproduzíveis pelo código. [README](../../../README.md) · [Recortes](provas/recortes-de-fontes.txt) | Conferido |
| C24 | Localização dos artefatos e ordem sugerida de leitura | Roteiro de leitura por decisões e arquitetura. [README](../../../README.md) | Conferido |
| C25 | Base ancestral da main | Ancestralidade confirmada na candidata e na integração. [Saída](provas/pos-integracao.txt) | Pós-integração conferida |
| C26 | Nenhuma diferença fora do escopo entre a base e a main | Diff vazio nas áreas protegidas na candidata e na integração. [Saída](provas/pos-integracao.txt) | Pós-integração conferida |

## Repetir antes da submissão

1. Clonar o próprio fork sem `--depth` e selecionar a `main`.
2. Executar os três comandos do passo 1 e verificar que a revisão integrada contém as 16 ADRs e os documentos de arquitetura.
3. Ler as datas, hashes e caminhos nos documentos. Verificar os exemplos do passo 3.
4. Abrir o índice no GitHub, conferir o grafo e navegar pelos links.
5. Repetir o comando PlantUML do passo 7.
6. Seguir o roteiro de leitura do README e confrontar os exemplos com as fontes.

Os diagramas e saídas representam as verificações registradas acima. A avaliação oficial depende da comparação com a lista interna e da revisão efetivamente publicada.
