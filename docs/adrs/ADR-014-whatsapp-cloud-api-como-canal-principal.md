# ADR-014: WhatsApp pela Cloud API como canal principal, com SMS de reserva

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, com Marcos Teixeira, Juliana Prado e Beatriz Nogueira
- **Relações:**
  - amends [ADR-005](ADR-005-canais-de-lembrete-atras-de-uma-interface.md)
  - amends [ADR-006](ADR-006-sms-pela-twilio-como-canal-de-lembrete.md)
  - depends on [ADR-005](ADR-005-canais-de-lembrete-atras-de-uma-interface.md)

## Contexto e problema

O SMS era o único canal em uso. Era caro por mensagem, e os pacientes liam muito menos que o WhatsApp (Slack #geral, 2023-09-12 10:18). As clínicas pediam WhatsApp desde 2020 (Slack #arquitetura, 2020-03-10 10:06). Num piloto com 40 clínicas, em julho e agosto de 2023, as faltas caíram de 18% para 11% (Slack #geral, 2023-09-12 10:02).

## Opções consideradas

- **Continuar só no SMS:** descartada por custo e leitura. Os 18% do piloto são o resultado do SMS (10:15 e 10:18).
- **WhatsApp por um BSP, um revendedor da API:** o time olhou dois. Descartada porque eles cobram por mensagem em cima do preço da Meta e seriam mais um intermediário guardando dado de paciente (10:20 e 10:24).
- **WhatsApp direto na Cloud API da Meta:** adotada. Bastava um template aprovado e uma chamada HTTP por lembrete (10:25).

## Decisão

O WhatsApp, pela Cloud API da Meta, passa a ser o canal principal em todas as clínicas. O SMS da Twilio fica de reserva, para quem não deu o aceite ou quando a mensagem falha (10:00 e 10:01).

O canal entra como mais uma implementação de `CanalLembrete`. Uma cadeia tenta o WhatsApp e depois o SMS, na ordem fixa de `config/lembretes.php` (`16d93d2`).

## Consequências

### Positivas

- Nas clínicas do piloto, as faltas caíram de 18% para 11% (10:02).
- O job de envio quase não mudou (10:05).

### Negativas

- O WhatsApp só vai para quem tem `aceita_whatsapp` marcado. O campo nasce desligado (`e1dc55f`), e o aceite pelo app ficou para uma versão seguinte (10:09).
- O envio depende de um template aprovado pela Meta (10:25).
- O custo do SMS continua existindo para quem não aceitou ou quando o WhatsApp falha (10:01).

## Lacunas e divergências

- As fontes não divergem sobre o motivo.
- **Needs Input:** o piloto é de julho e agosto de 2023, mas o canal só aparece na `main` em 2023-09-05 (`174d1ba`). Falta saber com qual código e por qual integração o piloto rodou.
- **Needs Input:** os nomes e os preços dos dois BSPs não foram registrados.

## Evidências

- **Commits:** `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`.
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- **Rastros:** [Slack #geral](../../contexto/slack/geral.md), [Slack #arquitetura](../../contexto/slack/arquitetura.md).
