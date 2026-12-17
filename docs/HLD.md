# HLD da Horalis: estado atual

Retrato do sistema no último commit de código da `main` (`989d7cc`, 2025-11-18), conferido nos arquivos. Os dois commits seguintes do repositório base só acrescentam `contexto/` e o enunciado.

Duas origens de informação aparecem aqui, e elas têm pesos diferentes:

- **Código:** tudo o que não traz ressalva foi lido no repositório.
- **Rastros:** a infraestrutura de produção não está no repositório. O que se sabe dela vem do Slack, da ata e do postmortem, com data. Pode ter mudado.

`docs/ARQUITETURA.md` descreve o sistema de 2019 e não serve como referência do estado atual.

## 1. Objetivo técnico

Atender várias clínicas com uma única aplicação de agendamento:

- painel web para recepção e profissionais: agenda, pacientes, anexos e lista de espera;
- API para o app do paciente: horários livres, marcação, reagendamento e cancelamento;
- lembretes automáticos das consultas das próximas 24 horas, por WhatsApp ou SMS.

Os dados de saúde de uma clínica não podem aparecer para outra. Em fevereiro de 2025 eram 900 clínicas ativas (Slack #geral, 2025-02-03 10:00).

## 2. Arquitetura geral

É um monólito em PHP 8.2 com Laravel 10 ([ADR-002](adrs/ADR-002-monolito-laravel-com-telas-em-blade.md)). O mesmo código roda em três processos: a aplicação web, o worker da fila e o scheduler.

Os diagramas C4 retratam o mesmo sistema:

- [C1, contexto](c4/horalis-c1.puml)
- [C2, containers](c4/horalis-c2.puml)
- [C3, componentes da aplicação](c4/horalis-c3.puml)

### Containers

| Container | Tecnologia | Papel |
| --- | --- | --- |
| nginx | nginx 1.27 | Recebe o HTTP, entrega os arquivos estáticos e repassa o PHP por FastCGI |
| app | PHP-FPM 8.2, Laravel 10 | Painel em Blade e API `/api/v1` |
| worker | `queue:work` | Processa as filas `notificacoes` e `default` e envia os lembretes |
| scheduler | `schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos |
| postgres | PostgreSQL 16 | Banco principal ([ADR-001](adrs/ADR-001-postgresql-como-banco-de-dados.md)) |
| redis | Redis 7.2 | Fila, sessões, cache e travas |
| s3 | API S3 | Guarda os anexos. No desenvolvimento, é o `adobe/s3mock` |

Fonte: `docker-compose.yml` e `docker/Dockerfile`.

### Sistemas externos

- **App do paciente:** cliente da API. O código dele não está no repositório.
- **WhatsApp Cloud API (Meta):** canal principal dos lembretes.
- **Twilio:** SMS de reserva.
- **Sentry:** recebe os erros não tratados.

### Produção

A produção fica na AWS ([ADR-009](adrs/ADR-009-infraestrutura-de-producao-na-aws.md)). Segundo os rastros de 2021 e 2022: banco no RDS, Redis no ElastiCache, anexos no S3, duas instâncias da aplicação atrás de um balanceador e um contêiner de worker (postmortem, contexto da infraestrutura). O RDS ainda era usado em fevereiro de 2024 (Slack #arquitetura, 2024-02-07 09:40). Nenhuma fonte diz quantas instâncias existem hoje nem onde o scheduler roda em produção.

## 3. Componentes

| Componente | Onde | O que faz |
| --- | --- | --- |
| Painel | `app/Http/Controllers`, `resources/views` | Telas em Blade, sem build de JavaScript |
| API v1 | `app/Http/Controllers/Api/V1`, `app/Http/Resources/AgendamentoResource.php` | Endpoints do app do paciente |
| Identificação da clínica | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php` | Descobre a clínica pelo usuário autenticado e a guarda durante a requisição |
| Escopo por clínica | `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` | Filtra as consultas por `tenant_id` e preenche o campo na criação |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Calcula horários livres, conflitos, bloqueios e feriados. Usado pelo painel e pela API |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária |
| Hash de CPF | `app/Criptografia/HashCpf.php` | Gera o valor usado na busca por CPF |
| Lembretes | `app/Lembretes` | Interface `CanalLembrete`, fábrica, cadeia com fallback e canais de WhatsApp, SMS e log |
| Enfileirador | `app/Console/Commands/EnfileirarLembretes.php` | Seleciona os agendamentos e despacha um job por lembrete |
| Job de envio | `app/Jobs/EnviarLembreteAgendamento.php` | Monta a mensagem e envia pelo canal |
| Evento de status | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners` | A cada troca de status, registra no log e, no cancelamento, marca a lista de espera. Roda no mesmo processo |

Há ainda dois comandos manuais: `relatorios:faltas`, com as faltas por profissional no mês, e `pacientes:criptografar`, que converte dados antigos.

## 4. Fluxo de requisição

### Painel

1. O navegador chama o nginx, que repassa ao PHP-FPM.
2. O grupo `web` abre a sessão, guardada no Redis ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)), e confere o CSRF.
3. `auth` exige login. `tenant` busca a clínica do usuário e a define no `TenantContext`.
4. O controller consulta os models, já filtrados por `tenant_id` ([ADR-013](adrs/ADR-013-tabelas-compartilhadas-com-tenant-id.md)), e devolve uma view Blade.

No download de anexo, a aplicação confere o acesso e redireciona o navegador para uma URL do S3 válida por 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)).

### App do paciente

1. O app envia e-mail, senha e slug da clínica para `/api/v1/auth/token` e recebe um token do Sanctum ([ADR-008](adrs/ADR-008-tokens-opacos-do-sanctum-para-o-app.md)).
2. Nas chamadas seguintes, `auth:sanctum` valida o token e `tenant` define a clínica do dono dele.
3. Na marcação, a API abre uma transação, trava o registro do profissional e confere o conflito. Responde 409 se o horário foi ocupado e 422 se está fora da agenda.

### Lembretes

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant P as PostgreSQL
    participant R as Redis
    participant W as Worker
    participant M as WhatsApp Cloud API
    participant T as Twilio

    loop a cada 10 minutos
        S->>P: agendamentos ativos das próximas 24 h, por clínica e no fuso dela
        S->>R: trava de 1 hora por agendamento
        S->>R: um job por lembrete, na fila notificacoes
    end
    W->>R: pega o job
    W->>P: carrega o agendamento e confere se ainda vale
    alt paciente aceitou WhatsApp
        W->>M: mensagem com template
        opt a chamada falhou
            W->>T: SMS
        end
    else sem aceite
        W->>T: SMS
    end
    W->>P: grava lembrete_enviado_em
```

A fila com worker é da [ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md). Os canais vêm das ADRs [005](adrs/ADR-005-canais-de-lembrete-atras-de-uma-interface.md), [006](adrs/ADR-006-sms-pela-twilio-como-canal-de-lembrete.md) e [014](adrs/ADR-014-whatsapp-cloud-api-como-canal-principal.md).

## 5. Modelo de dados

Todas as clínicas usam as mesmas tabelas, no schema `public`, separadas por `tenant_id` ([ADR-013](adrs/ADR-013-tabelas-compartilhadas-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    profissionais ||--o{ disponibilidades : ""
    profissionais |o--o{ bloqueios : "vazio bloqueia a clínica toda"
    pacientes ||--o{ agendamentos : ""
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : ""
    agendamentos ||--o{ anexos : ""
    pacientes ||--o{ lista_espera : ""
    profissionais |o--o{ lista_espera : "opcional"
    servicos |o--o{ lista_espera : "opcional"
    pacientes ||--o{ personal_access_tokens : "tokens do app"
```

Para não poluir, o diagrama omite a ligação de `tenants` com as outras tabelas que têm `tenant_id`: `disponibilidades`, `bloqueios`, `agendamentos`, `anexos` e `lista_espera`.

Pontos que importam:

- **`tenants`:** nome, slug e fuso horário da clínica.
- **`pacientes`:** `cpf` criptografado, `cpf_hash` para busca, senha do app e `aceita_whatsapp`. O e-mail é único por clínica.
- **`agendamentos`:** `notas_clinicas` criptografado. O status vai de `agendado` a `confirmado`, `cancelado`, `faltou` ou `realizado`. `inicio` e `fim` guardam o horário local da clínica, sem fuso.
- **`anexos`:** só os metadados. O arquivo fica no S3, em `tenants/{tenant}/agendamentos/{agendamento}/`.
- **`users`:** equipe das clínicas, com um papel (`admin`, `recepcao` ou `profissional`). O e-mail é único no sistema todo.
- **Apoio:** `failed_jobs` e `password_resets`.

A criptografia por campo é da [ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md).

## 6. Interfaces públicas

### API do app, `/api/v1`

REST com a versão na URL ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-dentro-do-monolito.md)). Exceto a rota do token, todas pedem `Authorization: Bearer`. O limite é de 60 requisições por minuto.

| Método e rota | O que faz |
| --- | --- |
| `POST /api/v1/auth/token` | Login do paciente |
| `GET /api/v1/horarios` | Horários livres de um profissional, num dia |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, 20 por página |
| `POST /api/v1/agendamentos` | Marca ou reagenda, com `reagendar_de` |
| `DELETE /api/v1/agendamentos/{id}` | Cancela |

### Painel

Rotas web com sessão: login, `/agenda`, `/agendamentos`, `/anexos`, `/pacientes`, `/profissionais` e `/lista-espera`. A lista completa está em `routes/web.php`.

### Operação

`GET /health` responde `{"status": "ok"}`, sem login.

### Saídas

| Destino | Protocolo | Tempo limite |
| --- | --- | --- |
| WhatsApp Cloud API | HTTPS, JSON | 10 s |
| Twilio | HTTPS, formulário | 10 s |
| S3 | HTTPS, API S3 | padrão do SDK |
| Sentry | HTTPS | padrão do SDK |

## 7. Escalabilidade

- **Aplicação:** sessão, cache e anexos ficam fora do disco local, então dá para ter várias instâncias (ADRs [010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md) e [011](adrs/ADR-011-sessoes-no-redis.md)).
- **Lembretes:** o scheduler só enfileira, e o envio fica com o worker. `withoutOverlapping` e a trava por agendamento evitam despachos repetidos.
- **Job de lembrete:** 3 tentativas, com limite de 30 s cada. A espera é de 30 s antes da segunda e de 120 s antes da terceira. O valor de 300 s configurado só valeria com uma quarta tentativa. O limite de 60 s do worker fica para jobs sem limite próprio, e o Redis devolve um job preso depois de 90 s.
- **Banco:** uma migration roda uma vez para todas as clínicas. Todas dividem as mesmas tabelas, e o crescimento de uma afeta as outras.
- **Busca de pacientes:** `ilike` com curinga nos dois lados. Em 2023, o time avaliou que bastava para a maior clínica, com cerca de 30 mil pacientes (Slack #geral, 2023-06-06 10:32).

## 8. Segurança

- **Separação entre clínicas:** escopo global por `tenant_id`, com testes em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Equipe:** e-mail e senha, com sessão. **Pacientes:** token opaco do Sanctum, que não expira.
- **Dados sensíveis:** `cpf` e `notas_clinicas` criptografados pela aplicação. As senhas usam hash.
- **Chaves:** `APP_KEY` para a criptografia e `CPF_HASH_KEY` para o hash do CPF, ambas no ambiente.
- **Anexos:** acesso por URL temporária. Segundo o Slack (2021-08-10 11:08), o bucket de produção bloqueia acesso público e tem criptografia.
- **Upload:** até 10 MB, em `pdf`, `jpg`, `png` ou `txt`.
- **Painel:** proteção CSRF e cookie `same_site` `lax`.

## 9. Observabilidade

- **Logs:** saem no stderr (`LOG_CHANNEL=stderr` em `.env.example`). Há registro de mudança de status, de falha em cada canal de lembrete e de aviso da lista de espera.
- **Erros:** o Sentry recebe as exceções não tratadas. No `.env.example`, o rastreamento de desempenho está desligado (`SENTRY_TRACES_SAMPLE_RATE=0`).
- **Filas:** os jobs que esgotam as tentativas vão para `failed_jobs`.
- **Saúde:** `/health` só confirma que o PHP responde.
- **Lacuna:** não há métricas de negócio nem alerta no repositório. O postmortem previa um alerta no Sentry, que seria configurado fora daqui.

## 10. Riscos

São problemas vistos na leitura do código. Nenhum foi corrigido, porque está fora do escopo deste trabalho.

### Dados e acesso

1. **O escopo por clínica falha aberto.** Sem clínica no contexto, `TenantScope` não filtra nada. É o caso do worker e dos comandos. Os usos atuais filtram na mão ou buscam pelo id, mas um job novo pode misturar clínicas sem dar erro. Na gravação, o banco também não protege: `tenant_id` aceita nulo em todas as tabelas da clínica, menos em `lista_espera`.
2. **Os papéis não limitam nada.** `papel` existe, mas `ehAdmin()` não é usado e não há policies. Qualquer usuário do painel vê as notas clínicas da sua clínica.
3. **Tokens do app não expiram e não há como revogar pelo sistema.** A revogação simples foi o motivo da [ADR-008](adrs/ADR-008-tokens-opacos-do-sanctum-para-o-app.md), mas nenhuma rota ou tela apaga tokens.
4. **O login do painel não limita tentativas.** A API tem limite, a rota `/login` não.
5. **A perda da chave é a perda dos dados.** Não há no repositório procedimento para trocar `APP_KEY` ou `CPF_HASH_KEY`.
6. **Telefone, e-mail e data de nascimento ficam em texto claro.** A orientação da DPO cobria só CPF e notas clínicas.

### Agenda e lembretes

7. **O painel pode marcar dois pacientes no mesmo horário.** A API usa transação com trava, mas `app/Http/Controllers/AgendamentoController.php` confere e grava sem nenhuma das duas, e o banco não tem restrição para isso.
8. **Configuração ausente vira silêncio.** O driver padrão dos canais é `log`. Se faltar a variável em produção, o lembrete só vai para o log, com telefone e mensagem, e fica marcado como enviado.
9. **O fallback cobre só erro na chamada HTTP.** Não há retorno de entrega do WhatsApp. Uma mensagem aceita pela Meta e não entregue não gera SMS.
10. **Um lembrete pode sair duas vezes.** O job envia e só depois grava `lembrete_enviado_em`. Se cair entre os dois passos, a nova tentativa envia de novo.
11. **A lista de espera não avisa ninguém.** O listener grava `avisado_em` e escreve no log, sem mandar mensagem. Também não há tela nem rota para incluir alguém na lista.
12. **Paciente já cadastrado não consegue aceitar WhatsApp.** `aceita_whatsapp` nasce desligado e só é gravado no cadastro (`app/Http/Controllers/PacienteController.php`). Não há rota para editar paciente, nem no painel nem na API. Quem entrou antes de setembro de 2023 continua no SMS, a não ser que o dado seja mudado direto no banco.
13. **Os feriados móveis pararam em 2020.** `config/feriados.php` não tem datas depois de 2020-06-11.

### Operação

14. **A aplicação deixou de confiar no balanceador.** `69b2887` configurou isso em 2021, e o upgrade para o Laravel 10 (`40d1dc9`) apagou, sem explicação. Se a produção ainda tem balanceador, a aplicação vê o IP dele no lugar do IP do cliente. O limite de requisições do login da API, que é por IP, passaria a ser dividido por todos os pacientes.
15. **O Redis concentra fila, sessão, cache e travas.** Se ele cair, param o login do painel e os lembretes.
16. **Faltam cadastros no sistema.** O comando `tenants:criar` saiu em `827b1b7`, sem substituto. Também não há rota para criar profissional, serviço, disponibilidade ou bloqueio. As fontes não dizem como esses dados entram.
17. **A v1 da API já mudou de formato.** `5da94bb` trocou campos da resposta, apesar do acordo de não quebrar o contrato ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-dentro-do-monolito.md)).
18. **A produção não está documentada.** Não há infraestrutura como código, e `docs/ARQUITETURA.md` descreve um sistema que não existe mais.
