# ADR-008: Tokens opacos do Sanctum para autenticar o app

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira e Juliana Prado
- **Relações:**
  - amended by [ADR-013](ADR-013-tabelas-compartilhadas-com-tenant-id.md)
  - depends on [ADR-007](ADR-007-api-rest-versionada-na-url-dentro-do-monolito.md)

## Contexto e problema

O paciente passaria a acessar a API pelo celular. Era preciso autenticar o app e conseguir derrubar o acesso quando o paciente perde o aparelho ou a clínica o bloqueia (Slack #arquitetura, 2021-02-17 10:20 e 10:24).

## Opções consideradas

- **JWT com `tymon/jwt-auth`:** proposta pela Beatriz, que já tinha usado. Por ser stateless, é difícil de revogar. As saídas discutidas foram uma blacklist no cache ou token curto com refresh, e o Rafael avaliou que isso seria reinventar sessão em cima de JWT (10:20 a 10:27).
- **Laravel Sanctum, com token opaco guardado no banco:** adotada.

## Decisão

Autenticar o app com o Sanctum, com um token por dispositivo. Revogar um token é apagar a linha dele no banco. Também pesou o fato de ser um pacote oficial do Laravel, com uma dependência de terceiro a menos (10:27 a 10:30).

No dia seguinte ficou definido que a tabela de tokens moraria no schema da clínica. O app mandaria o slug da clínica no login e no header `X-Clinica` (2021-02-18 15:20).

## Consequências

### Positivas

- A revogação não exige blacklist nem refresh (10:27).

### Negativas

- O paciente faz login antes de o sistema saber a clínica, então o app precisa informá-la (2021-02-18 15:12).
- Os tokens ficam presos ao banco. Na unificação das clínicas eles não foram copiados, e os pacientes precisaram entrar de novo (aviso do comando em `f60eb60`).

## Emenda

A [ADR-013](ADR-013-tabelas-compartilhadas-com-tenant-id.md) mudou onde os tokens ficam e como a clínica é descoberta. A tabela foi para o schema único (`08fab1a`), e o header `X-Clinica` deixou de ser usado: a clínica vem do dono do token (`9356b12`). O slug continua obrigatório no login. O uso do Sanctum não mudou.

## Lacunas e divergências

- As fontes não divergem sobre o motivo.
- **Needs Input:** os tokens não expiram (`'expiration' => null` em `config/sanctum.php`, desde `4381c6b`). Falta saber se isso foi decidido ou se é só o valor padrão do pacote.

## Evidências

- **Commits:** `4381c6b`, `e75f608`, `f60eb60`, `08fab1a`, `9356b12`.
- **Arquivos:** `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (removido em `9356b12`).
- **Rastros:** [Slack #arquitetura](../../contexto/slack/arquitetura.md).
