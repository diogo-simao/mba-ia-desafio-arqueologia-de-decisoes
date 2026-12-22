# ADR-011: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, com Thiago Fonseca
- **Relações:**
  - depends on [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)
  - depends on [ADR-009](ADR-009-infraestrutura-de-producao-na-aws.md)
  - relates to [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A sessão do painel ficava em arquivo, no disco de cada servidor. Com duas instâncias atrás do balanceador, o usuário que trocava de máquina perdia a sessão e era deslogado "do nada" (Slack #arquitetura, 2021-08-10 10:46 e 10:47). O problema apareceu junto com o dos anexos (ADR-010).

## Opções consideradas

- **Voltar a uma instância só:** adotada apenas como paliativo (10:50 e 10:51).
- **Sessão no Redis que a empresa já tinha no ElastiCache:** adotada.

**Needs Input:** as fontes não citam outras saídas, como sessão no banco ou afinidade de sessão no balanceador.

## Decisão

Guardar as sessões no Redis, reaproveitando a conexão que já existia para a fila. Segundo o Rafael, era só trocar o `SESSION_DRIVER` (11:06 e 11:13).

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador com a sessão compartilhada (2021-08-18 08:50).
- Não foi preciso subir serviço novo (11:06).

### Negativas

- O login do painel passou a depender do Redis, que já sustentava a fila (`config/session.php`, `config/queue.php`). As fontes não registram discussão sobre esse acúmulo.

## Lacunas e divergências

O commit que implementa (`4e96d46`) também mudou o cache de arquivo para Redis, sem citar isso no título.

**Needs Input:** nenhuma fonte explica a troca do cache. A trava de lembretes duplicados da ADR-004 usa esse cache.

## Evidências

- **Commits:** `4e96d46`.
- **Arquivos:** `config/session.php`, `config/cache.php`, `.env.example`.
- **Rastros:** [Slack #arquitetura](../../contexto/slack/arquitetura.md).
