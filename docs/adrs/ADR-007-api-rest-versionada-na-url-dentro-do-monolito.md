# ADR-007: API REST versionada na URL, dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima e Beatriz Nogueira
- **Relações:**
  - depends on [ADR-002](ADR-002-monolito-laravel-com-telas-em-blade.md)

## Contexto e problema

A primeira versão do app do paciente precisava ver horários livres, marcar, listar e cancelar agendamentos. O sistema só tinha telas Blade (Slack #arquitetura, 2021-02-17 10:00 e 10:02).

Uma restrição pesou no contrato: não dá para forçar a atualização de um app de loja, e há pacientes que ficam meses com a versão antiga (10:10).

## Opções consideradas

- **REST com a versão na URL:** adotada.
- **REST com a versão no header:** levantada pelo Marcos como mais "correta". Perdeu porque, na URL, a versão é mais fácil de ver no log e de rotear, e no app muda só a URL base (10:13 a 10:16).
- **GraphQL:** era o plano de 2019 em `docs/ARQUITETURA.md`. **Needs Input:** a conversa de 2021 não menciona GraphQL, e nenhuma fonte diz por que o plano foi abandonado.
- **API num serviço separado:** **Needs Input.** O Rafael definiu que a API moraria no mesmo monólito (10:03), sem registrar motivo nem alternativa.

## Decisão

Expor uma API REST em `/api/v1`, em `routes/api.php`, dentro do mesmo projeto Laravel. O contrato da v1 não quebra. Se mudar muito, nasce uma `/api/v2`, e a v1 continua viva até os pacientes atualizarem (10:10 a 10:16).

## Consequências

### Positivas

- A API entrou em produção pouco mais de um mês depois (2021-03-24 10:05).
- O app 3.0, de 2023, continuou na v1 (2023-08-01 14:30).

### Negativas

- O time assume manter versões antigas no ar enquanto houver app desatualizado (10:11).
- A promessa de não quebrar a v1 depende de cuidado em cada mudança. Em `5da94bb`, a resposta de agendamentos trocou `profissional_id` e `servico_id` por objetos aninhados, dentro da própria v1. As fontes não dizem se isso afetou alguma versão do app.

## Lacunas e divergências

`docs/ARQUITETURA.md` fala em GraphQL, e o código é REST. O documento é anterior à decisão e descreve um plano, por isso o código e o Slack prevalecem. As lacunas estão em "Opções consideradas".

## Evidências

- **Commits:** `e75f608` (prefixo `v1`), `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`, `5da94bb`.
- **Arquivos:** `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`.
- **Rastros:** [Slack #arquitetura](../../contexto/slack/arquitetura.md), [ARQUITETURA.md](../ARQUITETURA.md).
