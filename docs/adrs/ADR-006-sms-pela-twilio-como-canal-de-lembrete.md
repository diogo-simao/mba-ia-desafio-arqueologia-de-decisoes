# ADR-006: SMS pela Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima e Helena Duarte, com Marcos Teixeira e Juliana Prado
- **Relações:**
  - amended by [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal.md)
  - depends on [ADR-005](ADR-005-canais-de-lembrete-atras-de-uma-interface.md)

## Contexto e problema

Os lembretes saíam por e-mail, e os pacientes não liam. Seis clínicas disseram a mesma coisa à Helena, e na Odonto Vila Mariana as faltas chegaram a 22% em fevereiro de 2020 (Slack #arquitetura, 2020-03-10 10:02 e 10:03).

## Opções consideradas

- **Continuar só no e-mail, com texto e horário melhores:** proposta pelo Marcos e descartada. O paciente não abria o e-mail, então o horário não resolveria (10:12 a 10:15).
- **WhatsApp:** pedido por muitas clínicas, mas adiado. A API oficial era "bem burocrática" na época (10:06 e 10:10).
- **SMS pela Twilio:** adotada.

**Needs Input:** as fontes não citam outro provedor de SMS. O Rafael só registrou que a Twilio tinha API simples e número brasileiro (10:18). Falta saber se houve comparação de preço ou de entrega.

## Decisão

Enviar os lembretes por SMS, usando a Twilio como provedor externo. O SMS dava para fazer rápido e atendia ao que as clínicas pediam.

## Consequências

### Positivas

- O canal entrou em produção seis dias depois, primeiro nas três clínicas parceiras (2020-03-16 11:45).
- Continua útil como reserva do WhatsApp (ADR-014).

### Negativas

- O custo é por mensagem. Em 2023, o Rafael descreveu o SMS como caro e muito menos lido que o WhatsApp (Slack #geral, 2023-09-12 10:18).
- O envio depende da estabilidade de um terceiro. Em março de 2024, a Twilio deu timeouts e jobs de lembrete ficaram presos (Slack #arquitetura, 2024-03-12 09:50).

## Emenda

A [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal.md) tirou o SMS da posição de canal principal. Ele passou a atender quem não aceitou WhatsApp e os casos em que o envio por WhatsApp falha.

## Lacunas e divergências

- **Needs Input:** o Slack diz que o SMS entrou primeiro só nas três parceiras (2020-03-16 11:45), mas o código escolhe um canal único para todas as clínicas, pela variável `LEMBRETES_CANAL` (`8aad430`, `ecca671`). Falta saber como a entrada parcial foi feita.
- **Needs Input:** não há medição do efeito do SMS sobre as faltas logo após 2020. O único número é o de 18% no piloto de 2023.
- **Needs Input:** o canal de e-mail ficou no código até `5b4aca3` (2023-12-05), e nenhuma fonte explica por que saiu naquele momento. A fábrica de canais já não o usava desde `16d93d2`.

## Evidências

- **Commits:** `8aad430`, `ecca671`, `13eb367` (telefone sem DDD), `5b4aca3`, `16d93d2`.
- **Arquivos:** `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`, `app/Lembretes/Canais/EmailCanal.php` (removido em `5b4aca3`).
- **Rastros:** [Slack #arquitetura](../../contexto/slack/arquitetura.md), [Slack #geral](../../contexto/slack/geral.md).
