# ADR-013: Tabelas compartilhadas com `tenant_id` e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca e Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)
  - amends [ADR-008](ADR-008-tokens-opacos-do-sanctum-para-o-app.md)
  - depends on [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md)

## Contexto e problema

Em 2022-04-12, uma coluna nova levou cerca de 5h30 para passar pelos 380 schemas. Enquanto isso, clínicas ainda não migradas recebiam erro 500 (postmortem). Qualquer solução precisava resolver dois pontos: o tempo de migration crescia com o número de clínicas, e todo deploy com migration abria um estado misto (ata de 2022-05-20, contexto).

## Opções consideradas

- **(a) Manter os schemas e migrar em paralelo:** o protótipo reduzia o tempo para perto de 50 minutos. Descartada porque o tempo continuaria crescendo e o estado misto continuaria existindo.
- **(b) Um banco por clínica:** descartada. Piorava a migração e a gestão de conexões.
- **(c) Schema único com Row Level Security do PostgreSQL:** descartada. Conflitava com o reaproveitamento de conexões, com risco de uma requisição herdar a clínica da anterior, e ninguém do time dominava RLS. O Rafael registrou que a ideia pode ser revista.
- **(d) Schema único com coluna `tenant_id` e escopo global na aplicação:** adotada.

## Decisão

Guardar os dados de todas as clínicas nas mesmas tabelas, com `tenant_id`. A trait `BelongsToTenant` filtra as consultas e preenche o campo na criação. Um middleware identifica a clínica pelo usuário logado ou pelo dono do token.

A unificação só podia começar depois da criptografia da [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md), como pediu a DPO.

## Consequências

### Positivas

- A migration roda uma vez só, com o `php artisan migrate` normal, e o deploy deixa de ter estado misto (ata, opção d).
- Caem o número de conexões e o volume de metadados no banco (ata, efeito colateral citado pelo Thiago).

### Negativas

- Uma consulta que fuja do escopo pode trazer dados de outra clínica. A mitigação combinada foi ter testes de isolamento e revisão obrigatória de `withoutGlobalScopes` e `DB::table` (ata, riscos; `f61f605`).
- A separação física deixou de existir (ata, riscos).
- A reescrita do comando de lembretes na unificação trouxe um erro de fuso, que adiantou lembretes em 3 horas até 2022-11-08 (Slack #geral, 2022-11-08 21:53 a 21:56, `81c9949`).

## Lacunas e divergências

**As fontes divergem sobre o motivo.** Em 2023-10-17, montando uma apresentação para o conselho, a Helena escreveu que "a unificação do banco foi pra economizar no RDS". O Thiago respondeu que a conta caiu bastante depois disso (Slack #geral, 15:00 e 15:04). A ata diz o contrário: a economia era um efeito colateral, "não foi motivo da escolha", e o motivo era o deploy.

Fonte adotada: a ata. Ela foi escrita no dia da decisão, por quem participou, e trata a economia de forma explícita. O postmortem confirma a origem, porque a reunião existiu para cumprir uma ação dele. A Helena não estava na reunião e escreveu de memória, 17 meses depois. O Thiago confirmou a queda da conta, sem confirmar o motivo.

**A ata e o código divergem num detalhe.** A ata diz que os jobs levariam o `tenant_id` no payload. Desde `827b1b7`, o job de lembrete leva só o `agendamentoId`.

**Datas.** A janela de migração em produção foi no sábado anterior a 2022-06-27 (Slack #arquitetura, 2022-06-27 09:10). O commit que remove o código de schemas é de 2022-06-28 (`827b1b7`).

## Evidências

- **Commits:** `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`, `d7a7363`.
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `app/Console/Commands/UnificarSchemas.php` (removido em `d7a7363`).
- **Rastros:** [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md), [e-mail da DPO](../../contexto/emails/2022-05-03-dpo-criptografia.md), [Slack #geral](../../contexto/slack/geral.md), [Slack #arquitetura](../../contexto/slack/arquitetura.md).
