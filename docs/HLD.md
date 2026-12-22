# Horalis — arquitetura atual

> Retrato do código em [`683762f`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/tree/683762ff17c93179b597bb06c703a80d82d82d06). O [índice de decisões](adrs/README.md) explica como o sistema chegou a esse desenho. A [arquitetura de 2019](ARQUITETURA.md) descreve o MVP.

## 1. Objetivo técnico

A recepção precisa marcar uma consulta, o paciente precisa encontrá-la no app e o lembrete precisa chegar a tempo. Os três caminhos usam a mesma agenda. A fronteira mais importante é a clínica, chamada de *tenant* no código. Saber quem está autenticado e a qual clínica pertence determina quais dados cada requisição deve alcançar.

O Horalis oferece um painel para a equipe e uma API para o app. O código do app fica fora deste repositório. O sistema também administra anexos de consultas e executa tarefas em segundo plano. Veja [quem usa o sistema e com quais serviços ele se comunica](adrs/avaliador/diagramas/horalis-c1.svg). A [fonte C1](c4/horalis-c1.puml) permite editar o diagrama.

## 2. Arquitetura geral

O [monólito PHP com Laravel e Blade](adrs/ADR-002-monolito-laravel-blade.md) atende navegador e app. A mesma imagem PHP 8.2 com Laravel 10 roda em três processos com funções diferentes. O processo web responde à requisição, o agendador seleciona lembretes e o worker executa os envios. Uma marcação bem-sucedida não precisa esperar a resposta de um provedor de mensagens.

O [C2 renderizado](adrs/avaliador/diagramas/horalis-c2.svg) ([fonte PlantUML](c4/horalis-c2.puml)) mostra os **sete serviços** do [Compose de desenvolvimento](../docker-compose.yml). As imagens e as portas abaixo pertencem a esse ambiente. O [Dockerfile](../docker/Dockerfile) e o [manifesto do Composer](../composer.json) identificam o runtime e as integrações.

| Serviço | Tecnologia | Responsabilidade e comunicação |
| --- | --- | --- |
| `nginx` | Nginx 1.27.5 | Recebe HTTP na porta 8080 do host, serve arquivos de `public` e encaminha PHP por FastCGI para `app:9000`. [Configuração](../docker/nginx/default.conf) |
| `app` | PHP-FPM 8.2, Laravel 10 | Processa o painel e a API. Acessa o banco, a sessão, o cache e os anexos. |
| `scheduler` | Laravel Artisan, `schedule:work` | Lê as consultas no banco e despacha jobs para Redis. Ganhou processo próprio em [`d93c79b`](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/d93c79ba68e899bda630e253308c6f2448b2a726). O commit registra a separação no ambiente de desenvolvimento. O motivo e a organização do agendamento em produção permanecem sem confirmação. Veja o [candidato avaliado](adrs/README.md#candidato-arquitetural-fora-da-seleção). |
| `worker` | Laravel Artisan, `queue:work redis` | Consome `notificacoes` e `default`. Confere o agendamento no banco e executa a [entrega assíncrona](adrs/ADR-006-fila-redis-worker.md). |
| `postgres` | PostgreSQL 16.15 | [Banco principal](adrs/ADR-001-postgresql.md) acessado por PDO/SQL. O Compose monta um volume de dados e cria também um banco para testes. |
| `redis` | Redis 7.2.16 | Reúne fila, [sessões do painel](adrs/ADR-013-sessoes-redis.md), cache e travas. A [configuração](../config/database.php) distingue as conexões `default` e `cache` e usa Predis por padrão. |
| `s3` | Adobe S3Mock 4.7.0 | Emula a API S3 no desenvolvimento. Cria o bucket de anexos ao iniciar e publica a porta 9090. O restante do código usa o [disco S3](../config/filesystems.php). A [troca do simulador em 2025](https://github.com/LucasBiason/mba-ia-desafio-arqueologia-de-decisoes/commit/23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c) retirou o serviço auxiliar e o volume nomeado do ambiente local. |

Há duas perspectivas para o armazenamento. O C1 mostra a integração externa de objetos compatível com S3. O C2 e o C3 mostram o serviço local que representa essa integração. Em produção, a [migração para a AWS](adrs/ADR-011-infraestrutura-aws.md) e o [postmortem de 2022](postmortems/2022-04-12-deploy-travado.md) documentam RDS, ElastiCache e duas instâncias de aplicação atrás de um balanceador naquela época. Os arquivos atuais não comprovam quantas instâncias existem hoje nem como o ambiente produtivo é provisionado.

## 3. Componentes e responsabilidades

O [C3 renderizado](adrs/avaliador/diagramas/horalis-c3.svg) ([fonte PlantUML](c4/horalis-c3.puml)) abre o container `app`. O agendador e o worker executam partes da mesma base de código em seus próprios processos.

| Parte do monólito | O que faz e onde conferir |
| --- | --- |
| Entrada HTTP | O [RouteServiceProvider](../app/Providers/RouteServiceProvider.php) carrega os grupos web e API. O [Kernel](../app/Http/Kernel.php) organiza sessão, proteção de formulários, limitação de chamadas e o middleware de clínica. |
| Identidade e isolamento | [IdentificarTenant](../app/Http/Middleware/IdentificarTenant.php) define o [TenantContext](../app/Tenancy/TenantContext.php) a partir do usuário ou paciente autenticado. [BelongsToTenant](../app/Tenancy/BelongsToTenant.php) associa o filtro aos modelos e preenche a clínica na criação se o campo estiver vazio e o contexto ativo. |
| Painel | [AgendaController](../app/Http/Controllers/AgendaController.php) reúne a agenda do dia, os filtros e o resumo por status. [PacienteController](../app/Http/Controllers/PacienteController.php) trata cadastro, histórico, busca por nome com `ILIKE` e busca exata por CPF. O servidor devolve telas [Blade](../resources/views/layouts/painel.blade.php). |
| API do paciente | [Horário](../app/Http/Controllers/Api/V1/HorarioController.php) e [agendamentos](../app/Http/Controllers/Api/V1/AgendamentoController.php) usam o paciente autenticado nas operações da agenda. [AgendamentoResource](../app/Http/Resources/AgendamentoResource.php) seleciona os dados da resposta. |
| Agenda | [Disponibilidade](../app/Agenda/Disponibilidade.php) calcula faixas livres e verifica feriados, bloqueios e sobreposição. É uma classe PHP compartilhada pelo painel e pela API. |
| Arquivos e campos protegidos | [ArmazenamentoAnexos](../app/Anexos/ArmazenamentoAnexos.php) separa o arquivo dos metadados. [HashCpf](../app/Criptografia/HashCpf.php) produz o índice de busca. Os modelos aplicam os casts de criptografia. |
| Eventos internos | [Agendamento](../app/Models/Agendamento.php) salva uma mudança efetiva de status e emite [AgendamentoStatusAlterado](../app/Events/AgendamentoStatusAlterado.php). O [registro dos listeners](../app/Providers/EventServiceProvider.php) liga o evento ao log e à lista de espera. Os dois listeners são síncronos. |
| Lembretes | O [comando](../app/Console/Commands/EnfileirarLembretes.php) seleciona os IDs. O [job](../app/Jobs/EnviarLembreteAgendamento.php) prepara a mensagem. O [provedor da aplicação](../app/Providers/AppServiceProvider.php) resolve o [contrato de canal](adrs/ADR-007-contrato-canal-lembrete.md) por meio da [fábrica](../app/Lembretes/FabricaDeCanais.php). |

## 4. Fluxos de requisição e processamento

### Uma consulta marcada pelo app

1. O app obtém um token com clínica, e-mail e senha. Nas chamadas protegidas, o Sanctum identifica o paciente e o middleware carrega a clínica desse paciente.
2. Nginx encaminha o pedido a PHP-FPM. Em `POST /api/v1/agendamentos`, o [controller](../app/Http/Controllers/Api/V1/AgendamentoController.php) lê a duração do serviço e calcula o fim. Para remarcar, procura o agendamento anterior entre os ativos do próprio paciente.
3. Dentro da transação, o controller bloqueia a linha do profissional ativo com `lockForUpdate`. Verifica sobreposição e horários livres. Um conflito devolve 409 e um horário fora da agenda devolve 422.
4. A API cria o agendamento, cancela o anterior se houver remarcação e responde 201. A seleção do lembrete acontece em outro momento.

No [painel](../app/Http/Controllers/AgendamentoController.php), o caminho é diferente. Ele confere a clínica dos identificadores, calcula o fim e rejeita dia bloqueado ou conflito. A gravação não usa a mesma transação com bloqueio nem exige que o horário figure na lista de faixas livres da API.

### Um cancelamento e a lista de espera

A mudança para `cancelado` aciona [AvisarListaEspera](../app/Listeners/AvisarListaEspera.php). O listener seleciona entradas pendentes da mesma clínica e data, sem profissional definido ou para o profissional da consulta. Ele preenche `avisado_em` e grava um log. **Esse campo não comprova contato com o paciente.** Não há chamada de canal nem despacho de job nesse listener.

### Um anexo aberto pela recepção

O [controller](../app/Http/Controllers/AnexoController.php) valida o arquivo e localiza o agendamento dentro do contexto da clínica. O serviço grava o objeto sob um caminho com clínica, agendamento e identificador aleatório, depois grava os metadados no banco. Ao abrir o anexo, a aplicação localiza o registro e redireciona o navegador para uma [URL pré-assinada de dez minutos](adrs/ADR-012-anexos-s3.md). O navegador baixa o arquivo diretamente do armazenamento.

### Um lembrete, da seleção ao envio

1. A cada dez minutos, o [agendador](../app/Console/Kernel.php) chama `lembretes:enfileirar` com `withoutOverlapping`. Para cada clínica, o comando calcula a [janela de 24 horas](../config/lembretes.php) no fuso dela. Seleciona consultas agendadas ou confirmadas, ainda sem marca de envio.
2. Uma marca em cache por agendamento vale uma hora. Se `Cache::add` conseguir gravá-la, o comando despacha apenas o ID do agendamento para `notificacoes`. O worker recarrega o registro e suas relações. Se a consulta tiver sumido, estiver inativa ou já tiver marca de envio, o job termina ali.
3. A [cadeia de canais](../app/Lembretes/CanalComFallback.php) tenta [WhatsApp com aceite](adrs/ADR-016-whatsapp-com-fallback-sms.md) e telefone. Se o paciente não for elegível ou a tentativa falhar, tenta [SMS via Twilio](adrs/ADR-008-sms-twilio.md) com telefone. Se nenhum canal concluir, lança uma exceção.
4. Quando o canal retorna sem erro, o job grava `lembrete_enviado_em`. Os dois drivers usam [log por padrão](../app/Lembretes/Canais/LogCanal.php). Nesse modo há registro local, sem chamada ao provedor. Mesmo com envio externo habilitado, o campo não atesta leitura pelo paciente.

## 5. Modelo de dados

O [schema único](adrs/ADR-015-schema-unico-tenant-id.md) reúne os registros em `public`. Uma clínica possui várias pessoas da equipe, pacientes e profissionais. O vínculo de negócio passa por `tenant_id`. O [escopo global](../app/Tenancy/TenantScope.php) só acrescenta a condição quando existe contexto ativo.

| Conjunto | Relações relevantes |
| --- | --- |
| [Clínica](../app/Models/Tenant.php), [usuário](../app/Models/User.php) e [paciente](../app/Models/Paciente.php) | A clínica tem slug e fuso. Usuários do painel têm papel. Pacientes podem ter senha do app e aceite de WhatsApp. A [tabela de tokens](../database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php) referencia o titular por tipo e ID. |
| [Profissional](../app/Models/Profissional.php), [disponibilidade](../app/Models/Disponibilidade.php), [bloqueio](../app/Models/Bloqueio.php) e [serviço](../app/Models/Servico.php) | Um profissional tem várias faixas semanais. Um bloqueio pode valer para um profissional ou para toda a clínica. O serviço define a duração em minutos. |
| [Agendamento](../app/Models/Agendamento.php) e [anexo](../app/Models/Anexo.php) | Cada consulta liga paciente, profissional e serviço, com início, fim, status e eventual marca de lembrete. Uma consulta admite vários anexos. O banco guarda caminho, nome, tipo e tamanho. |
| [Lista de espera](../app/Models/ListaEspera.php) | Cada entrada liga paciente, clínica e data desejada. Profissional e serviço são opcionais. [Estrutura da tabela](../database/migrations/2023_08_08_152000_create_lista_espera_table.php). |

## 6. Interfaces públicas e integrações

| Consumidor | Entrada ou saída | Proteção e formato |
| --- | --- | --- |
| Navegador da equipe | [Rotas web](../routes/web.php) de login, agenda, pacientes, profissionais, anexos e lista de espera | HTML com Blade e sessão. A agenda e os cadastros exigem autenticação e clínica. |
| App do paciente | [REST com versão na URL](adrs/ADR-009-api-rest-versionada.md). `POST /api/v1/auth/token`, `GET /api/v1/horarios`, `GET` e `POST /api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}` | [Rotas JSON](../routes/api.php) com [tokens Bearer do Sanctum](adrs/ADR-010-tokens-sanctum.md) após o login. A remarcação usa `reagendar_de` no POST. |
| Operação | `GET /health` e [comando de faltas](../app/Console/Commands/RelatorioFaltas.php) | Resposta HTTP JSON pública. O relatório é uma operação local pelo Artisan com clínica e mês opcional. |
| Serviços de mensagens | [Cloud API da Meta](../app/Lembretes/Canais/WhatsAppCloud.php) e [Twilio](../app/Lembretes/Canais/SmsTwilio.php) | O worker usa HTTPS. A Meta recebe um template JSON com autenticação Bearer. O Twilio recebe um formulário com autenticação Basic. Cada cliente define dez segundos de timeout. |
| Armazenamento e erros | [S3](../config/filesystems.php) e [Sentry](adrs/ADR-005-captura-de-excecoes-sentry.md) | O serviço de anexos usa o adaptador de objetos. O mecanismo de exceções usa o SDK do Sentry quando configurado. |

## 7. Escalabilidade e disponibilidade

O painel pode compartilhar estado entre instâncias porque as sessões ficam no Redis e os anexos no armazenamento de objetos. O processamento em fila permite executar o worker separado do atendimento web. O Compose define um serviço para cada papel. Não há meta de throughput, número atual de réplicas em produção ou garantia de alta disponibilidade demonstrável no repositório.

As migrations de tabelas operacionais rodam uma vez para toda a base. Já o processamento de lembretes continua percorrendo as clínicas uma a uma. Aumentar o número de workers pode ajudar a consumir a fila, mas não reduz por si só o tempo dessa seleção.

O [job](../app/Jobs/EnviarLembreteAgendamento.php) declara três tentativas, timeout de 30 segundos e uma sequência de espera de 30, 120 e 300 segundos. O worker do Compose especifica 60 segundos de timeout e a [conexão Redis](../config/queue.php) usa `retry_after` de 90 segundos. A lista de esperas não significa três novas tentativas além da primeira.

## 8. Segurança e privacidade

- **Painel.** O [login](../app/Http/Controllers/Auth/LoginController.php) regenera a sessão. O logout a invalida e renova o token CSRF. O grupo web inclui proteção CSRF. Os papéis estão no modelo, mas as rotas de negócio exibem `auth` e `tenant`, sem uma matriz de permissões por papel demonstrada ali.
- **App.** O [login de API](../app/Http/Controllers/Api/V1/AuthController.php) resolve o slug antes de procurar o e-mail e verificar a senha. O token recebe um nome de dispositivo. [Sanctum](../config/sanctum.php) não fixa expiração global. O [limitador da API](../app/Providers/RouteServiceProvider.php) define 60 requisições por minuto por identificador de usuário disponível ou IP.
- **Isolamento.** Os modelos com a trait usam a clínica ativa. O [teste de isolamento](../tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php) descreve cenários de acesso cruzado no painel e no app. A [migration de unificação](../database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php) criou `tenant_id` anulável em sete tabelas preexistentes. A proteção depende também da aplicação.
- **Dados de saúde.** A [criptografia de campos](adrs/ADR-014-criptografia-de-campos.md) protege `pacientes.cpf` e `agendamentos.notas_clinicas`. A busca compara um HMAC-SHA256 dos dígitos do CPF com chave própria. A [suíte de criptografia](../tests/Feature/CriptografiaTest.php) documenta a leitura direta no banco e a conversão de registros antigos.

## 9. Observabilidade e operação

A rota [`/health`](../routes/web.php) responde com `status` igual a `ok`. Seu corpo não executa sondagens explícitas de banco, fila, S3 ou provedores. O [entrypoint de desenvolvimento](../docker/entrypoint.sh) aguarda o PostgreSQL, executa migrations e seed ao iniciar o PHP-FPM e cria o arquivo usado pelo healthcheck do Compose. O worker e o scheduler aguardam esse sinal do serviço `app`.

O [log padrão](../config/logging.php) usa `stack` com `single`. Há registros para [mudanças de status](../app/Listeners/RegistrarMudancaDeStatus.php), avisos da lista de espera e falhas de canal. A [configuração da fila](../config/queue.php) prevê a tabela `failed_jobs` para falhas definitivas. O [handler de exceções](../app/Exceptions/Handler.php) integra o Sentry. O [destino e a amostragem](../config/sentry.php) variam com o ambiente. Esses arquivos não comprovam que exista um alerta de produção ativo para cada falha.

## 10. Riscos e limites da leitura

| Situação observável | O que pode acontecer |
| --- | --- |
| [Filtro condicional](../app/Tenancy/TenantScope.php) e [job que recebe só o ID](../app/Jobs/EnviarLembreteAgendamento.php) | Sem contexto ativo, o escopo não restringe a consulta. O worker depende da integridade do ID e dos vínculos do agendamento. Uma consulta direta ao banco também contorna o escopo. |
| A [gravação pelo painel](../app/Http/Controllers/AgendamentoController.php) confere conflito antes de inserir, sem o bloqueio usado pela API | Duas requisições concorrentes podem observar o mesmo intervalo como disponível. A validação de horários também difere entre os dois caminhos. |
| O [envio](../app/Jobs/EnviarLembreteAgendamento.php) precede a gravação da marca | Uma interrupção entre os dois passos pode levar a outra tentativa após o provedor aceitar a mensagem. A trava de uma hora e a consulta da marca reduzem a duplicação sem garantir entrega única. |
| O [canal de log](../app/Lembretes/Canais/LogCanal.php) registra telefone e mensagem, que pode conter link de teleconsulta | Quem tem acesso aos logs pode ver dados do paciente. Da mesma forma, quem obtém a URL temporária de anexo pode usá-la enquanto for válida. |
| [AvisarListaEspera](../app/Listeners/AvisarListaEspera.php) marca a entrada sem chamar um provedor | Uma tela que trate `avisado_em` como confirmação de contato pode induzir a recepção a erro. |

São riscos identificados por leitura de código. A ocorrência, a frequência e o impacto atual em produção exigiriam evidências operacionais.
