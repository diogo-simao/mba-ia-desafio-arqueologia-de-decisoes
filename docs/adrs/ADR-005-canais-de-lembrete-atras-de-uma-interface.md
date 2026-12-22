# ADR-005: Canais de lembrete atrás de uma interface

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, com Marcos Teixeira e Juliana Prado
- **Relações:**
  - amended by [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal.md)
  - relates to [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

O SMS ia entrar como novo canal de lembrete (ADR-006), e a Helena avisou que um dia haveria WhatsApp e pediu para deixar preparado (Slack #arquitetura, 2020-03-10 10:22). O job de envio da ADR-004 chamava o e-mail diretamente.

## Opções consideradas

- **O job chamar a Twilio diretamente:** descartada pelo Rafael em favor da interface, para que o WhatsApp fosse "só mais uma" implementação quando viesse (2020-03-10 10:24).
- **Interface `CanalLembrete`, com uma implementação por canal:** adotada.
- **Cada clínica escolher o próprio canal nas configurações:** levantada pela Juliana (10:25) e deixada de lado. O Rafael preferiu "por enquanto simples" (10:27).

**Needs Input:** as fontes não dizem se outra forma de separar os canais foi avaliada, como as Notifications do Laravel.

## Decisão

O job conhece apenas a interface `CanalLembrete`. E-mail e SMS viram implementações dela. Há um canal único para todas as clínicas, escolhido por configuração no `.env`.

## Consequências

### Positivas

- O WhatsApp entrou em 2023 quase sem mexer no job. Nas palavras da Juliana, "a interface de 2020 se pagou" (Slack #geral, 2023-09-12 10:05 e 10:06).
- O ambiente de desenvolvimento ganhou um canal que só escreve no log (`8e6ba6a`).

### Negativas

- As clínicas não escolhem o canal (2020-03-10 10:27).
- Todos os canais recebem o mesmo texto simples. O e-mail perdeu o template HTML e o nome da clínica no assunto (`850b301`).

## Emenda

A [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal.md) mudou duas partes desta decisão. A interface ganhou o método `aceita()`, e o canal único no `.env` deu lugar a uma cadeia fixa em `config/lembretes.php`. O job continua conhecendo só a interface.

## Lacunas e divergências

- As fontes não divergem sobre o motivo. A lacuna das alternativas está em "Opções consideradas".
- O Slack diz que o SMS entrou primeiro em três clínicas, e o código só permite um canal para todas. A lacuna está registrada na [ADR-006](ADR-006-sms-pela-twilio-como-canal-de-lembrete.md).

## Evidências

- **Commits:** `850b301`, `8aad430`, `ecca671`, `8e6ba6a`, `16d93d2`.
- **Arquivos:** `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/Canais/LogCanal.php`, `config/lembretes.php`, `app/Mail/LembreteConsulta.php` (removido em `850b301`).
- **Rastros:** [Slack #arquitetura](../../contexto/slack/arquitetura.md), [Slack #geral](../../contexto/slack/geral.md).
