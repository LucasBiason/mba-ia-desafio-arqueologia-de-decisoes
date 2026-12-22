# Horalis — por que a agenda funciona assim?

Em abril de 2022, uma mudança para registrar o convênio de uma consulta levou cerca de cinco horas e meia para chegar a todas as clínicas. A explicação começa em 2019, quando uma consulta SQL sem o filtro certo parecia o risco mais urgente. Três anos depois, a solução adotada para proteger os dados tinha se tornado um problema de deploy.

Essa história é uma boa entrada para a [investigação arquitetural descrita no enunciado original](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md). O objetivo foi descobrir quais escolhas moldaram o Horalis, o que mudou de lá para cá e até onde as fontes permitem explicar os motivos.

## Por onde começar

1. **Para entender o problema de 2022**, leia a [decisão de separar os schemas](docs/adrs/ADR-003-schema-por-clinica.md), o [relato do incidente](docs/postmortems/2022-04-12-deploy-travado.md), a [condição para proteger os dados](docs/adrs/ADR-014-criptografia-de-campos.md) e a [decisão de unificar as tabelas](docs/adrs/ADR-015-schema-unico-tenant-id.md).
2. **Para explorar as demais escolhas**, use a [linha do tempo das 16 ADRs](docs/adrs/README.md). O índice contém o grafo de relações e os candidatos descartados pelos três Es.
3. **Para trabalhar no sistema atual**, abra o [HLD](docs/HLD.md). Ele acompanha uma marcação, um cancelamento, um anexo e um lembrete até o último passo que aparece no código.
4. **Para visualizar o sistema**, abra as imagens renderizadas na tabela abaixo. As fontes editáveis usam PlantUML com a biblioteca C4.
5. **Para conferir a entrega**, siga o [roteiro de avaliação](docs/adrs/avaliador/README.md), com os comandos e as evidências organizados na ordem de verificação.

## Diagramas da arquitetura

| Diagrama | Imagem | Vetor ampliável | Fonte editável |
| --- | --- | --- | --- |
| C1 — Pessoas e sistemas externos | [PNG](docs/adrs/avaliador/diagramas/horalis-c1.png) | [SVG](docs/adrs/avaliador/diagramas/horalis-c1.svg) | [PlantUML](docs/c4/horalis-c1.puml) |
| C2 — Containers e protocolos | [PNG](docs/adrs/avaliador/diagramas/horalis-c2.png) | [SVG](docs/adrs/avaliador/diagramas/horalis-c2.svg) | [PlantUML](docs/c4/horalis-c2.puml) |
| C3 — Componentes da aplicação | [PNG](docs/adrs/avaliador/diagramas/horalis-c3.png) | [SVG](docs/adrs/avaliador/diagramas/horalis-c3.svg) | [PlantUML](docs/c4/horalis-c3.puml) |
| Relações entre ADRs | [PNG](docs/adrs/avaliador/diagramas/relacoes.png) | [SVG](docs/adrs/avaliador/diagramas/relacoes.svg) | [Mermaid interativo](docs/adrs/README.md#relações) |

![Contexto do Horalis](docs/adrs/avaliador/diagramas/horalis-c1.png)

O [HLD](docs/HLD.md) explica os três níveis em detalhes. Abra os vetores para ampliar os diagramas de containers e componentes.

## Como a investigação foi conduzida

A primeira leitura foi a [nota da Camila](contexto/LEIA-ME.md). Ela avisa que houve conversas perdidas e que parte do material vem de lembranças. Isso muda o peso de uma frase como “a unificação foi para economizar”. O comentário existe no [canal geral em outubro de 2023](contexto/slack/geral.md#L103-L105). Na [ata de maio de 2022](contexto/atas/2022-05-20-reuniao-tenancy.md), a equipe tinha registrado a possível economia como efeito colateral. O próprio postmortem já pedia uma revisão do isolamento por causa do deploy. Por isso a ADR preserva as duas versões e explica por que o problema de implantação tem evidência mais forte.

Usei o **OpenAI Codex** para organizar as fontes, reconstruir as decisões e redigir os documentos. Uma segunda sessão fez uma revisão independente das evidências, dos vínculos e das interpretações do código. Essa revisão técnica é assistida por IA. A conferência humana é uma etapa distinta.

### Roteiro da investigação

| Etapa | Investigação e orientação à IA | Conferência |
| --- | --- | --- |
| 1. Delimitar | Ler a nota de contexto, fixar a revisão de referência e preservar o histórico completo. | Comparar a árvore entregue à revisão de origem; limitar as alterações aos documentos permitidos. |
| 2. Mapear | Ler atas, e-mail, Slack, arquitetura antiga e postmortem. Separar a data dos acontecimentos da data de exportação. | Identificar a fonte de cada informação e as lacunas declaradas pela equipe. |
| 3. Localizar | Percorrer `git log --reverse` e usar `git show` para localizar introduções, ajustes e remoções. | Abrir os diffs e confirmar caminhos, hashes e datas; para arquivos removidos, apontar uma revisão em que existiam. |
| 4. Selecionar | Aplicar os três Es (estrutural, evidente e estável) e separar as decisões dos candidatos descartados. | Conferir a relevância arquitetural de cada candidato e registrar a justificativa de exclusão. |
| 5. Reconstruir | Redigir uma ADR por decisão, com opções, consequência, status, data e evidências. | Distinguir adoção, motivação e consequência; registrar divergências e perguntas sem resposta como **Needs Input**. |
| 6. Relacionar | Ordenar as ADRs e vincular substituições, emendas e dependências. | Comparar o índice, o grafo Mermaid, os metadados de cada ADR e o estado vigente. |
| 7. Desenhar | Elaborar HLD e C1, C2 e C3 a partir das rotas, modelos, processos e Compose da revisão [`683762f`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/tree/683762ff17c93179b597bb06c703a80d82d82d06). | Conferir nomes, fronteiras, protocolos, fluxos e riscos contra o código; compilar e ler os diagramas. |
| 8. Revisar | Fazer uma leitura independente da reconstrução e percorrer os critérios de avaliação. | Conferir a integridade das fontes, as referências e a coerência dos documentos, deixando identificadas as verificações que dependem da lista interna do avaliador. |

O procedimento usou a estrutura MADR, a regra dos três Es e a separação dos níveis C4. As instruções de análise e geração foram adaptadas para preservar os status e a marcação **Needs Input** em inglês, os textos em português, as datas ISO e os commits verificáveis. Como o trabalho reconstrói uma arquitetura existente, os diagramas partiram do código, do Compose e do HLD. As incertezas históricas permaneceram nas ADRs e os riscos atuais ficaram no HLD.

## Prompts de trabalho

Os dois recortes abaixo condensam as instruções adaptadas para conduzir as passagens de análise e desenho. O primeiro exige que cada justificativa tenha uma origem identificável.

```text
Para cada decisão, separe o que o commit mudou do motivo que o rastro registra.
Mostre onde a escolha aparece pela primeira vez, confira a data e procure uma
fonte que a contradiga. Se faltarem motivação ou alternativas, escreva Needs
Input e a pergunta concreta. Confira histórico e HEAD antes de escolher status.
Registre uma decisão por ADR e aplique os três Es aos descartes.
```

O segundo obriga a seguir cada chamada até o componente que realmente executa o trabalho.

```text
Reconstrua C1, C2 e C3 pelo Compose, pelas rotas e pelos handlers do HEAD.
Siga uma marcação, um download e um lembrete do primeiro ao último salto.
Qual processo faz cada chamada? Onde há apenas um log? Identifique os sete
serviços de desenvolvimento, a fronteira do app e o protocolo de cada relação
do C2. Separe os serviços condicionais dos que sobem com o Compose.
```

## Onde a IA errou e como a leitura mudou

### 1. O nome do comando levou as notas clínicas para a tabela errada

O primeiro levantamento do Codex atribuiu CPF e notas ao modelo `Paciente`, apoiado no nome [CriptografarDadosPacientes](app/Console/Commands/CriptografarDadosPacientes.php). Ao abrir o método, aparecem duas passagens por tabelas diferentes. Os casts confirmam a divisão. O [CPF pertence ao paciente](app/Models/Paciente.php) e as [notas pertencem ao agendamento](app/Models/Agendamento.php). Essa é a divisão usada na ADR-014 e no modelo de dados do HLD.

### 2. “Avisar” parecia significar que uma mensagem saía da fila

O título do commit [`3f24942`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/3f249420ac7606110f1b7816dbcbea99f174ee0b) e o nome do listener levaram à hipótese de um job de aviso da lista de espera. O [método que trata o cancelamento](app/Listeners/AvisarListaEspera.php) apenas seleciona entradas, salva `avisado_em` e grava o log. O C3 mantém esse evento dentro da aplicação. O fluxo do worker no C2 corresponde aos lembretes de consulta.

### 3. Uma referência antiga quase colocou o MinIO no desenho atual

Na revisão por IA, o MinIO apareceu como serviço a conferir no C2. Ele consta da [configuração de 2021](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/blob/72295a38d27795c98bbb8ef6b4d4945ca217c90e/docker-compose.yml). O [diff de julho de 2025](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c) mostra sua retirada. O [Compose atual](docker-compose.yml) identifica `adobe/s3mock:4.7.0` no serviço `s3`. Os diagramas distinguem o simulador local da integração de armazenamento.

## Como conferir uma conclusão

Vale refazer um cruzamento curto. A [ata de unificação](contexto/atas/2022-05-20-reuniao-tenancy.md) previa levar a clínica no payload dos jobs. Rode o comando abaixo em um clone com histórico completo e procure o construtor do job.

```sh
git show 827b1b7 -- app/Jobs/EnviarLembreteAgendamento.php
```

O diff retira `tenantId`. Compare com o [job atual](app/Jobs/EnviarLembreteAgendamento.php) e com o [comando que o despacha](app/Console/Commands/EnfileirarLembretes.php). A seleção filtra a clínica e o job recebe só o ID do agendamento. É por isso que a intenção original aparece na ADR e o fluxo implementado aparece no HLD.

Para verificar a sintaxe dos três níveis, execute o comando na raiz do projeto. Ajuste o caminho do JAR do PlantUML conforme a instalação local.

```sh
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

A revisão usou Git e Python para conferir as referências, PlantUML com Graphviz para os três níveis C4 e Mermaid no navegador para o índice. O desenho se baseia no código e nos testes versionados. Os dados de demonstração do projeto permitem explorar o painel localmente, sem precisar acionar provedores de mensagens.
