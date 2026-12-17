# ADR-004: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira e Juliana Prado
- **Relações:**
  - relates to [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md)
  - relates to [ADR-005](ADR-005-canais-de-lembrete-atras-de-uma-interface.md)
  - relates to [ADR-009](ADR-009-infraestrutura-de-producao-na-aws.md)

## Contexto e problema

Pacientes recebiam o mesmo lembrete duas ou três vezes. O comando `lembretes:enviar` mandava os e-mails de forma síncrona e chegou a levar 14 minutos, mas o cron o chamava a cada 10. A execução seguinte começava antes de a anterior terminar e pegava os mesmos agendamentos (Slack #arquitetura, 2020-02-11 09:14 a 09:22).

## Opções consideradas

- **Só `withoutOverlapping` no agendador:** insuficiente sozinha. Resolvia a duplicação, mas a execução seguinte seria pulada e os lembretes atrasariam (2020-02-11 09:31). Entrou junto com a fila.
- **Fila com driver `database`:** descartada. O worker faria polling e lock na tabela `jobs` o tempo todo, pesando num Postgres que já ficava apertado na VPS. Também havia a dúvida de em qual schema a tabela ficaria (2020-02-12 10:15 e 10:16).
- **Fila no Amazon SQS:** descartada. A empresa não estava na AWS, e o Rafael não quis abrir uma conta só para ter fila (2020-02-12 10:18 e 10:19).
- **Fila no Redis com worker dedicado:** adotada.

## Decisão

Tirar o envio de dentro do comando. O comando passa a se chamar `lembretes:enfileirar`, só seleciona o que precisa sair e despacha um job por lembrete. O job `EnviarLembreteAgendamento` roda na fila `notificacoes`, no Redis, processado por um worker dedicado (Slack #arquitetura, 2020-02-12 10:25 e 10:26).

## Consequências

### Positivas

- O comando passou a rodar em 3 segundos, e as reclamações de lembrete duplicado pararam (2020-02-17 11:20 e 2020-02-18 09:05).
- Os jobs ficam no Redis e podem ser reprocessados. Foi assim que parte dos lembretes do incidente de 2022-04-12 saiu depois (postmortem).

### Negativas

- O ambiente ganhou dois serviços para operar, o Redis e o worker (`e4cf1d5`).
- Foi preciso uma trava por agendamento para não despachar o mesmo lembrete duas vezes se o worker atrasar (2020-02-12 10:28, `8142e75`).
- Os tempos limite do job, do worker e da conexão precisam combinar. Em 2024, com a Twilio instável, jobs presos e repetidos exigiram ajuste desses valores (2024-03-12 09:50 a 09:58, `83763e2`).

## Lacunas e divergências

- **Needs Input:** o Rafael disse que reveria a escolha se a empresa fosse para a AWS (2020-02-12 10:19). A mudança aconteceu em 2021 (ADR-009), e a fila continuou no Redis. Falta saber se o SQS foi reavaliado.
- O Slack diz que o worker rodava num contêiner (2020-02-17 09:40). O arquivo `scripts/supervisor/horalis-worker.conf` mostra o worker direto na VPS, sob o supervisor. Não dá para saber qual dos dois valeu em produção. Na AWS, ele é um contêiner (postmortem, contexto da infraestrutura).

## Evidências

- **Commits:** `e4cf1d5`, `2fb26b9`, `d79772d`, `6252025`, `8142e75`, `83763e2`.
- **Arquivos:** `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`, `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`), `scripts/supervisor/horalis-worker.conf` (removido em `cad4e26`).
- **Rastros:** [Slack #arquitetura](../../contexto/slack/arquitetura.md), [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md).
