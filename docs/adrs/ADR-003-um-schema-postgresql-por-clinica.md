# ADR-003: Um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima e Juliana Prado
- **Relações:**
  - superseded by [ADR-013](ADR-013-tabelas-compartilhadas-com-tenant-id.md)
  - depends on [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)
  - relates to [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas. O advogado da empresa recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra (ata de 2019-04-02, item 3).

## Opções consideradas

- **Um schema por clínica no mesmo banco:** adotada.
- **Banco único com uma coluna `clinica_id` em cada tabela:** descartada pelo risco de vazamento. Bastava uma consulta sem o filtro para mostrar dados de outra clínica (ata, item 3).

## Decisão

Cada clínica ganha o próprio schema, `clinica_<slug>`, com as mesmas tabelas. A aplicação identifica a clínica pelo usuário logado e aponta a conexão para o schema certo em cada requisição.

Na implementação, o middleware `app/Http/Middleware/DefinirSchemaTenant.php` trocava o `search_path` para o schema da clínica e o `public` (`7a4da6a`). As migrations das clínicas foram para `database/migrations/tenant` e rodavam em todos os schemas com o comando `tenants:migrate` (`797ec44`).

## Consequências

### Positivas

- Uma consulta sem filtro não enxergava outra clínica (ata, item 3).

### Negativas

- Foi preciso criar e manter um comando para migrar todos os schemas e outro para criar o schema de cada clínica nova (`797ec44`, `47031f4`). A ata já previa esse trabalho.
- O tempo de migration crescia com o número de clínicas. Em 2022-04-12, uma coluna nova levou cerca de 5h30 para passar por 380 schemas, e todas as clínicas tiveram erro em algum momento (postmortem).
- Durante o deploy havia um estado misto, com schemas migrados e não migrados atendendo o mesmo código (postmortem, causa raiz).

Essas duas últimas levaram à ADR-013. O código desta decisão saiu em `827b1b7`.

## Lacunas e divergências

**As fontes divergem sobre a origem da escolha.** `docs/ARQUITETURA.md` diz que o isolamento por schema "foi a orientação do advogado da empresa". A ata conta de outro jeito: o advogado pediu o isolamento mais forte que fosse viável, sem citar a técnica, e o time escolheu o schema depois de comparar com a coluna `clinica_id`.

Fonte adotada: a ata. Ela foi escrita no dia da reunião por quem participou e traz a alternativa descartada. O documento de arquitetura é de junho de 2019 (`fd9a487`), dois meses depois, e resume o assunto em uma frase. As duas fontes concordam no motivo de fundo, que é proteger dados de saúde.

**Detalhe do incidente.** O postmortem diz que os schemas foram migrados em ordem alfabética do slug. O comando ordenava por `id` (`app/Console/Commands/TenantsMigrate.php`, versão de `827eee1`). Isso não muda a causa do incidente.

## Evidências

- **Commits:** `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`, `827eee1`, `827b1b7` (remoção).
- **Arquivos, todos removidos em `827b1b7`:** `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`.
- **Rastros:** [ata do kickoff](../../contexto/atas/2019-04-02-kickoff-tecnico.md), [ARQUITETURA.md](../ARQUITETURA.md), [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md).
