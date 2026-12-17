# ADR-012: Criptografia de CPF e notas clínicas por campo

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO)
- **Relações:** nenhuma declarada aqui. A [ADR-013](ADR-013-tabelas-compartilhadas-com-tenant-id.md) depende desta.

## Contexto e problema

Depois do incidente de 2022-04-12, o time avaliava juntar os dados de todas as clínicas na mesma base. A DPO respondeu que a LGPD não proíbe isso, mas que a proteção que vinha "de graça" pela separação deixaria de existir. Uma consulta mal escrita ou alguém com acesso ao banco veria CPF e notas clínicas em texto claro (e-mail de 2022-05-03).

## Opções consideradas

- **Contar só com a criptografia de disco do banco gerenciado:** a DPO considerou insuficiente. Ela protege contra o roubo do disco ou do backup, mas não contra consultas nem acesso pela aplicação (e-mail, item 2).
- **Unificar primeiro e criptografar depois, ou fazer as duas coisas juntas:** não recomendada pela DPO (e-mail, item 4).
- **Criptografar os campos na aplicação, com um hash com chave para buscar por CPF, antes de unificar:** adotada.

**Needs Input:** as fontes não dizem se outras técnicas foram avaliadas, como criptografia no próprio PostgreSQL ou um serviço de chaves. A ata de 2022-05-20 já traz o cast `encrypted` do Laravel como definido.

## Decisão

Gravar `cpf` e `notas_clinicas` já criptografados pela aplicação, com o cast `encrypted` do Laravel. Como o CPF criptografado não pode ser pesquisado, guardar ao lado dele um `cpf_hash` (HMAC-SHA256 com chave própria), usado na busca da recepção.

A data é a da resposta em que o Rafael aceita a orientação (e-mail de 2022-05-04, 09:15).

## Consequências

### Positivas

- Quem olha a tabela vê só texto embaralhado (e-mail, item 1; conferido em `tests/Feature/CriptografiaTest.php`).
- A recepção continua buscando paciente por CPF (`98ff77d`).
- Pôs em produção a parte de código que a ADR-013 exigia antes da unificação: os campos criptografados e o `cpf_hash` (ata de 2022-05-20, "Condição para a migração"). A conversão dos dados antigos ficou sem confirmação, como está nas lacunas.

### Negativas

- O CPF só pode ser encontrado pelo número completo, por comparação de hash (`app/Http/Controllers/PacienteController.php`).
- A aplicação passou a depender de duas chaves guardadas fora do banco: a de criptografia e a do hash (e-mail, item 3; `config/app.php`).
- Os dados existentes precisaram ser convertidos em todos os schemas (`1896d92`).

## Lacunas e divergências

- As fontes não divergem sobre o motivo.
- **Needs Input:** em 2022-05-20 ainda faltava confirmar que a conversão tinha rodado em todos os schemas (ata, "Condição para a migração"). Nenhuma fonte posterior confirma.
- **Needs Input:** não há registro de como as chaves são guardadas em produção nem de uma política para trocá-las.

## Evidências

- **Commits:** `1be1d22`, `98ff77d`, `1896d92`, `0b019de`.
- **Arquivos:** `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- **Rastros:** [e-mail da DPO](../../contexto/emails/2022-05-03-dpo-criptografia.md), [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md).
