# Decisões arquiteturais da Horalis

As ADRs desta pasta foram reconstruídas em 2026, a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Ninguém as escreveu na época das decisões.

Como ler:

- **A data** é a da decisão, e não a da escrita da ADR.
- **Needs Input** marca o que as fontes não respondem. Antes de mudar algo que dependa disso, pergunte a quem estava lá.
- **Lacunas e divergências** mostra onde as fontes discordam e qual delas foi adotada.
- Para o retrato do sistema de hoje, veja o [HLD](../HLD.md).

## Linha do tempo

| Nº | Data | Decisão | Status | Observação |
| --- | --- | --- | --- | --- |
| 001 | 2019-04-01 | [PostgreSQL como banco de dados](ADR-001-postgresql-como-banco-de-dados.md) | Accepted | Motivo desconhecido |
| 002 | 2019-04-02 | [Monólito Laravel com telas em Blade](ADR-002-monolito-laravel-com-telas-em-blade.md) | Accepted | |
| 003 | 2019-04-02 | [Um schema PostgreSQL por clínica](ADR-003-um-schema-postgresql-por-clinica.md) | Superseded | Substituída pela 013. Fontes divergem |
| 004 | 2020-02-12 | [Fila no Redis com worker dedicado para os lembretes](ADR-004-fila-no-redis-com-worker-dedicado.md) | Accepted | |
| 005 | 2020-03-10 | [Canais de lembrete atrás de uma interface](ADR-005-canais-de-lembrete-atras-de-uma-interface.md) | Accepted | Emendada pela 014 |
| 006 | 2020-03-10 | [SMS pela Twilio como canal de lembrete](ADR-006-sms-pela-twilio-como-canal-de-lembrete.md) | Accepted | Emendada pela 014 |
| 007 | 2021-02-17 | [API REST versionada na URL, dentro do monólito](ADR-007-api-rest-versionada-na-url-dentro-do-monolito.md) | Accepted | |
| 008 | 2021-02-17 | [Tokens opacos do Sanctum para autenticar o app](ADR-008-tokens-opacos-do-sanctum-para-o-app.md) | Accepted | Emendada pela 013 |
| 009 | 2021-06-07 | [Infraestrutura de produção na AWS](ADR-009-infraestrutura-de-producao-na-aws.md) | Accepted | Motivo desconhecido |
| 010 | 2021-08-10 | [Anexos no S3 com URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | |
| 011 | 2021-08-10 | [Sessões do painel no Redis](ADR-011-sessoes-no-redis.md) | Accepted | |
| 012 | 2022-05-04 | [Criptografia de CPF e notas clínicas por campo](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md) | Accepted | |
| 013 | 2022-05-20 | [Tabelas compartilhadas com `tenant_id` e escopo global](ADR-013-tabelas-compartilhadas-com-tenant-id.md) | Accepted | Substitui a 003. Fontes divergem |
| 014 | 2023-09-12 | [WhatsApp pela Cloud API como canal principal, com SMS de reserva](ADR-014-whatsapp-cloud-api-como-canal-principal.md) | Accepted | Emenda a 005 e a 006 |

## Relações entre as ADRs

A seta sai da ADR que declara a relação. As linhas pontilhadas são `relates to`, que vale nos dois sentidos.

```mermaid
flowchart TB
    A001["001 PostgreSQL"]
    A002["002 Monólito Laravel e Blade"]
    A003["003 Schema por clínica (Superseded)"]
    A004["004 Fila no Redis"]
    A005["005 Interface de canais"]
    A006["006 SMS pela Twilio"]
    A007["007 API REST na URL"]
    A008["008 Tokens do Sanctum"]
    A009["009 Produção na AWS"]
    A010["010 Anexos no S3"]
    A011["011 Sessões no Redis"]
    A012["012 Criptografia por campo"]
    A013["013 Tabelas com tenant_id"]
    A014["014 WhatsApp principal"]

    A013 ==>|supersedes| A003
    A013 -->|amends| A008
    A014 -->|amends| A005
    A014 -->|amends| A006
    A014 -->|depends on| A005
    A003 --->|depends on| A001
    A006 -->|depends on| A005
    A007 --->|depends on| A002
    A008 -->|depends on| A007
    A010 -->|depends on| A009
    A011 -->|depends on| A004
    A011 -->|depends on| A009
    A013 -->|depends on| A012
    A003 -.-|relates to| A004
    A004 -.-|relates to| A005
    A004 -.-|relates to| A009
    A010 -.-|relates to| A011

    classDef antiga stroke-dasharray: 5 5
    class A003 antiga
```

## Candidatos que não viraram ADR

O filtro foi a regra dos 3 Es. A leitura que usei de cada um:

- **Estrutural:** muda a forma do sistema ou o modo como as partes conversam.
- **Evidente:** o efeito é visível para quem trabalha no sistema, e houve uma escolha a registrar.
- **Estável:** foi feita para durar, e não como teste, correção ou ajuste.

Basta falhar em um para ficar de fora.

| Candidato | Evidência | Onde falha | Por quê |
| --- | --- | --- | --- |
| Busca de pacientes com Scout e Meilisearch | `a08461f`, `0494bd3` e `8629f57`, revertidos em `a9de541`, `307e564` e `c99efbb`. [Slack #geral](../../contexto/slack/geral.md), 2023-05-09 11:10 e 2023-06-06 10:30 | Estável | Nasceu como teste de duas semanas e foi revertida por inteiro em menos de um mês. Não sobrou nada no sistema. O aprendizado: mais um serviço para manter, com pouco ganho no volume da época |
| Upgrades do Laravel e do PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | Estrutural e evidente | Manutenção de versão do framework já escolhido na ADR-002. A arquitetura não mudou, e nenhuma fonte registra alternativa |
| Versões de Postgres, Redis e nginx no compose | `ea99585`, `3962b4f`, `c83bd4a`, `989d7cc` | Estrutural e estável | Troca de versão do mesmo componente, com data para mudar de novo |
| Troca do php-cs-fixer pelo Pint e reformatação do código | `d179407`, `97ab0bf`. [Slack #geral](../../contexto/slack/geral.md), 2023-01-10 10:00 | Estrutural | Ferramenta de formatação. Mexeu em 120 arquivos sem mudar comportamento |
| Correção dos lembretes adiantados em 3 horas | `81c9949`. [Slack #geral](../../contexto/slack/geral.md), 2022-11-08 21:52 | Estrutural | Correção de um bug de fuso. Não houve escolha de arquitetura |
| Ajuste de timeout, tentativas e espera dos jobs | `83763e2`. [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2024-03-12 09:52 | Estrutural e estável | Calibragem de parâmetros da fila da ADR-004 depois de uma instabilidade. Aparece lá como consequência |
| Transação com trava ao marcar pela API (resposta 409) | `7be0a67` | Estrutural | Correção local de concorrência em um endpoint |
| Serviço de disponibilidade da agenda | `e3b2252`, `8cd4f7d` | Estrutural | Refatoração que junta regras repetidas em uma classe, `app/Agenda/Disponibilidade.php`. Não muda os limites do sistema |
| Evento de mudança de status do agendamento | `8aad4ed`, `9c5c3ab`, `3f24942` | Estrutural | É o caso mais próximo da linha. São um evento e dois listeners síncronos, dentro do mesmo processo. Nenhuma fonte trata isso como escolha de arquitetura. Se outros fluxos passarem a depender de eventos, merece uma ADR |
| Scheduler em contêiner próprio | `d93c79b` | Estrutural | Nova embalagem para o cron que já existia, feita logo depois da ida para a AWS (ADR-009) |
| Sentry | `2bc64ae`, `4e03756` | Estrutural | Biblioteca de monitoramento de erros, que sai sem mexer no desenho do sistema. Nenhuma fonte registra o motivo |
| Remoção do canal de e-mail | `5b4aca3` | Estrutural | Limpeza de código que a fábrica de canais já não usava desde `16d93d2`. A lacuna do motivo está na ADR-006 |
| Troca do MinIO pelo s3mock e saída do MailHog | `23ac85a`, `9ca4b39` | Estrutural | Só afeta o ambiente de desenvolvimento |
| Push notification do app | [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-11-03 15:30 | Evidente | A Beatriz pede revisão de um PR que "toca só na api". Nenhum commit da `main` traz push, e o código atual não tem nada disso |
| API GraphQL e microsserviço da agenda | [ARQUITETURA.md](../ARQUITETURA.md), "Próximos passos" | Evidente | Eram planos de 2019. Nunca houve commit nem decisão que os seguisse. Aparecem como lacuna nas ADRs 002 e 007 |
