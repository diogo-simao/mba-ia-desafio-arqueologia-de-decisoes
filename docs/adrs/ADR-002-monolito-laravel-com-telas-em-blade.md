# ADR-002: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima e Juliana Prado
- **Relações:** nenhuma declarada aqui. A [ADR-007](ADR-007-api-rest-versionada-na-url-dentro-do-monolito.md) depende desta.

## Contexto e problema

O MVP tinha três meses para entrar em produção nas três clínicas parceiras, e a CEO tratou o prazo como inegociável. O time de desenvolvimento era o Rafael e a Juliana. O escopo era feito de formulários e listagens: agenda, pacientes, marcação e lembretes (ata de 2019-04-02, itens 1 e 2).

## Opções consideradas

- **Monólito em PHP com Laravel e telas em Blade:** adotada.
- **Back-end em Node com uma SPA em React:** descartada. Ninguém do time tinha experiência real com essa combinação, e o prazo não comportava a curva de aprendizado (ata, item 2).

## Decisão

Construir um único projeto Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado.

Motivos registrados na ata:

- o time dominava PHP e Laravel e já tinha entregado projetos assim;
- com três meses, não cabia aprender uma stack nova nem manter dois projetos, API e front;
- as telas não pediam interface muito dinâmica.

O esqueleto do Laravel 5.8 entrou um dia antes da reunião (`c5c258b`), e o front-end que vinha com ele foi removido no mesmo dia (`92b00f0`). A data desta ADR é a da ata, onde a decisão e os motivos foram registrados.

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01 (Slack #arquitetura, 2019-07-01 09:00).
- Não há build de JavaScript: cada tela é uma view Blade com um CSS simples (`docs/ARQUITETURA.md`).

### Negativas

- O sistema nasceu sem API. Quando veio o app do paciente, em 2021, foi preciso criar uma (Slack #arquitetura, 2021-02-17 10:02).
- O próprio Rafael registrou que a escolha poderia ser revista se houvesse app ou front mais rico (ata, item 2).

## Lacunas e divergências

`docs/ARQUITETURA.md` previa separar a agenda num microsserviço em 2020. Não há commit nem conversa que comece isso, e a agenda continua dentro do monólito (`app/Agenda/Disponibilidade.php`).

**Needs Input:** falta saber por que o plano do microsserviço foi abandonado.

## Evidências

- **Commits:** `c5c258b`, `92b00f0`, `5a498bb` (layout base do painel).
- **Arquivos:** `composer.json`, `resources/views/layouts/painel.blade.php`, `routes/web.php`, `package.json` (removido em `92b00f0`).
- **Rastros:** [ata do kickoff](../../contexto/atas/2019-04-02-kickoff-tecnico.md), [ARQUITETURA.md](../ARQUITETURA.md), [Slack #arquitetura](../../contexto/slack/arquitetura.md).
