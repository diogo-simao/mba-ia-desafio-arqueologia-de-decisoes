# ADR-009: Infraestrutura de produção na AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisor:** Needs Input. O Rafael anunciou a migração, mas as fontes não dizem quem decidiu.
- **Relações:**
  - relates to [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

Desde 2019, tudo rodava numa única VPS cuidada pelo Rafael: nginx, PHP-FPM, PostgreSQL e cron (`docs/ARQUITETURA.md`). O deploy era um script por SSH (`48fa4b5`).

A decisão só aparece nas fontes depois de pronta. Em 2021-06-07, o Rafael avisou que a migração para a AWS tinha terminado na sexta anterior, com RDS, ElastiCache, aplicação e worker rodando lá, e que a VPS seria desligada no dia 30 (Slack #arquitetura, 2021-06-07 09:35).

**Needs Input:** nenhuma fonte diz qual problema a migração resolvia. Há registros de aperto na VPS em 2020, como o banco sobrecarregado à tarde (2020-02-12 10:15) e o disco em 85% (2020-05-06 14:20), mas ninguém os liga à mudança.

## Opções consideradas

- **AWS, com banco e Redis gerenciados:** adotada.
- **Needs Input:** as fontes não registram alternativas. Falta saber se foram avaliados outro provedor de nuvem, uma VPS maior ou a permanência na VPS.

## Decisão

Mover a produção da VPS para a AWS: banco no RDS, Redis no ElastiCache, aplicação e worker na nuvem, atrás de um balanceador.

A data desta ADR é a do anúncio, o primeiro registro explícito. O sinal mais antigo no código é de 2021-05-11, quando a aplicação passou a confiar no balanceador e a mandar logs para o stderr (`69b2887`). No dia seguinte ao anúncio, os scripts da VPS foram removidos (`cad4e26`).

## Consequências

### Positivas

- Em agosto de 2021, a aplicação ganhou uma segunda instância atrás do balanceador (Slack #arquitetura, 2021-08-10 09:12).
- O banco gerenciado tem criptografia de disco ativada (e-mail da DPO, 2022-05-03, item 2).

### Negativas

- A segunda instância expôs o que dependia do disco local. Anexos davam 404 e usuários eram deslogados (2021-08-10 10:42 a 10:47). As correções estão nas ADRs [010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e [011](ADR-011-sessoes-no-redis.md).
- Com um schema por clínica, o limite de conexões do RDS virou preocupação (ata de 2022-05-20, opção b).

## Lacunas e divergências

- Motivo, alternativas e decisor estão marcados como Needs Input acima.
- O repositório não tem a infraestrutura como código. O desenho da produção vem só dos rastros, e o mais detalhado é o postmortem de 2022.
- `docs/ARQUITETURA.md` ainda descreve a VPS como produção. Está desatualizado desde esta decisão.

## Evidências

- **Commits:** `69b2887`, `cad4e26`, `d93c79b` (scheduler em contêiner próprio), `3f8c39d` (rota de health check), `48fa4b5`.
- **Arquivos:** `docker-compose.yml`, `routes/web.php`, `scripts/deploy.sh` e `scripts/crontab` (removidos em `cad4e26`).
- **Rastros:** [Slack #arquitetura](../../contexto/slack/arquitetura.md), [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md), [e-mail da DPO](../../contexto/emails/2022-05-03-dpo-criptografia.md), [ARQUITETURA.md](../ARQUITETURA.md).
