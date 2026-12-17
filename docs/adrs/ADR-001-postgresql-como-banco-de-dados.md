# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisor:** Rafael Lima
- **Relações:** nenhuma declarada aqui. A [ADR-003](ADR-003-um-schema-postgresql-por-clinica.md) depende desta.

## Contexto e problema

A Horalis precisava de um banco relacional para o MVP. O projeto já nasceu com PostgreSQL: o primeiro commit (`c5c258b`, 2019-04-01) traz a conexão padrão `pgsql` em `config/database.php` e o serviço `postgres:11` no `docker-compose.yml`.

O kickoff técnico aconteceu no dia seguinte e só registrou o que já estava pronto: "Banco: Postgres (o Rafael já deixou configurado)". A ata detalha os motivos da stack e do isolamento das clínicas, mas não os do banco.

## Opções consideradas

- **PostgreSQL:** adotada.
- **Needs Input:** nenhuma fonte cita outro banco. Falta saber se MySQL ou outro foi avaliado antes do primeiro commit.

## Decisão

Usar PostgreSQL como banco principal.

**Needs Input:** o motivo da escolha não aparece em nenhuma fonte. Falta saber se foi experiência do Rafael, algum recurso específico (como os schemas usados depois na ADR-003) ou outro critério.

## Consequências

### Positivas

- O isolamento das clínicas da ADR-003 foi construído sobre schemas e `search_path`, recursos do PostgreSQL (`7a4da6a`).

### Negativas

Nenhuma fonte atribui uma desvantagem à escolha do PostgreSQL em si. Os rastros registram dois limites de operação do banco, que vêm da infraestrutura:

- Na VPS, o banco dividia a máquina com o resto da aplicação e ficava "apertado" à tarde. Isso pesou contra usar o próprio banco como fila (Slack #arquitetura, 2020-02-12 10:15).
- Em 2022, o limite de conexões do banco gerenciado já era uma preocupação (ata de 2022-05-20, opção b).

## Lacunas e divergências

As fontes não divergem. O motivo e as alternativas estão marcados como Needs Input acima.

## Evidências

- **Commits:** `c5c258b` (configuração inicial) e as trocas de versão `ea99585` (13), `3962b4f` (15), `c83bd4a` (16) e `989d7cc` (16.15).
- **Arquivos:** `config/database.php`, `docker-compose.yml`.
- **Rastros:** [ata do kickoff](../../contexto/atas/2019-04-02-kickoff-tecnico.md), [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), [Slack #arquitetura](../../contexto/slack/arquitetura.md).
