# Arqueologia de Decisões: Horalis

Este fork reconstrói as decisões arquiteturais da Horalis, um SaaS de agendamento para clínicas, a partir do código, do histórico do git e dos rastros que sobraram. São 14 ADRs, um índice com a linha do tempo, o HLD e os diagramas C4 do sistema atual.

O histórico mostra o que mudou e quando. O porquê só aparece em atas, e-mail, Slack e documentos antigos, e nem sempre aparece. Quando nenhuma fonte responde, a ADR traz **Needs Input** em vez de uma explicação plausível.

O [enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md) continua no repositório base.

## Por onde começar

1. [Índice das ADRs](docs/adrs/README.md): linha do tempo, grafo de relações e os 15 candidatos que ficaram de fora.
2. [HLD](docs/HLD.md): como o sistema está hoje, com os riscos encontrados na leitura.
3. Diagramas C4, em PlantUML: [C1, contexto](docs/c4/horalis-c1.puml), [C2, containers](docs/c4/horalis-c2.puml) e [C3, componentes](docs/c4/horalis-c3.puml).
4. As ADRs. Se for ler só algumas, vá na [003](docs/adrs/ADR-003-um-schema-postgresql-por-clinica.md) e na [013](docs/adrs/ADR-013-tabelas-compartilhadas-com-tenant-id.md). Elas contam a mudança mais cara do sistema, a ida e a volta do isolamento por schema, e nas duas as fontes divergem.

## Ferramentas de IA

| Ferramenta | Papel |
| --- | --- |
| Claude Code, com o modelo Claude Opus | Leu o histórico e os rastros, escreveu os documentos e os scripts de conferência |
| Subagente do Claude Code, com o modelo Claude Sonnet | Mapeou as decisões às cegas, sem ver o levantamento principal |
| Subagente do Claude Code, para revisão | Recebeu só os documentos, o repositório e os critérios de aceite, e procurou erros |

Os plugins de ADR e de C4 do professor não foram usados. O próprio enunciado avisa que o gerador de ADRs sai fora do formato pedido e que o de C4 parte de um FDD, que este repositório não tem.

Fora da IA, entraram o `git`, um script em Python para as conferências, o PlantUML em um container sem rede, para os diagramas não saírem da máquina, e o Mermaid em um navegador local, para ver se os grafos renderizam.

## Como o trabalho foi organizado

1. **Rastros primeiro.** A leitura começou pelo `contexto/LEIA-ME.md`, que diz o que se perdeu, e seguiu para atas, e-mail, Slack, postmortem e `docs/ARQUITETURA.md`.
2. **Histórico inteiro.** Os 163 commits foram lidos em ordem, com o diff dos relevantes, inclusive os revertidos.
3. **Código no HEAD.** Serviu para separar o que ainda existe do que só existiu.
4. **Mapeamento às cegas.** Um segundo agente fez o mesmo levantamento sem conhecer o primeiro. As diferenças entre os dois viraram pontos de conferência.
5. **ADRs, índice, HLD e C4, nessa ordem.** Cada motivo precisava apontar para uma mensagem, ata, e-mail ou commit.
6. **Conferência por script.** Para cada documento, ele verifica se os hashes existem e estão na `main`, se os caminhos existem no HEAD ou no histórico, se os links abrem e se a data da ADR bate com uma fonte citada. Também compara as relações das ADRs com as setas do Mermaid e põe cada horário de Slack citado ao lado da mensagem original.
7. **Revisão sem viés**, com as correções e uma nova rodada do script.

## Prompts

O pedido que abriu o trabalho, resumido nas partes que guiaram o método:

```text
Reconstrua as decisões arquiteturais da Horalis sem inventar nada. A fonte principal é o
git log inteiro, inclusive o que foi revertido. Cada afirmação aponta o commit ou o arquivo
de onde saiu. Separe o que é fato, o que é inferência e o que não dá para saber.

Confira por script se todos os hashes, caminhos e links citados existem e se o conteúdo
combina com o que o texto diz.

No fim, faça uma revisão sem viés com um subagente que receba só os documentos, o
repositório e os critérios de aceite. Corrija o que for real.
```

O do mapeamento às cegas, na íntegra, exceto pelo caminho local do repositório e pelas regras de só leitura:

```text
Você vai mapear as decisões arquiteturais de um sistema legado.

Fontes:
1. `git log --reverse` inteiro (163 commits) e o `git show` dos commits que parecerem
   relevantes, inclusive os revertidos.
2. `contexto/` (comece por `contexto/LEIA-ME.md`): atas, e-mail e dois canais do Slack.
3. `docs/ARQUITETURA.md` (escrito em 2019) e `docs/postmortems/`.
4. O código no HEAD.

Ignore o `README.md` da raiz: é o enunciado de um exercício e não é fonte sobre o sistema.

Para cada decisão arquitetural que você encontrar, devolva:
- título curto;
- data (AAAA-MM-DD) e de qual commit ou rastro ela saiu;
- motivo, com a fonte exata (arquivo e data/hora da mensagem, ou hash). Se nenhuma fonte diz
  o motivo, escreva NEEDS INPUT e o que falta saber. Não complete com o que soa razoável;
- alternativas registradas, com a fonte, ou NEEDS INPUT;
- commits que implementam (hash curto);
- relação com outras decisões (substitui, emenda, depende);
- se as fontes divergem sobre o motivo, quais são e em quem confiar.

Depois, em outra lista, os candidatos que você avaliou e que NÃO pedem ADR, pela regra dos
3 Es (estrutural, evidente, estável), com um hash cada.

Por fim, uma lista de mecanismos que existem HOJE no HEAD (containers, integrações externas,
middlewares, jobs, configuração de segurança), cada um com o arquivo que prova, e uma lista
de contradições entre o que os rastros dizem e o que o código faz hoje.

Responda em português do Brasil, em texto, no máximo 1800 palavras. A resposta será conferida
linha a linha contra as fontes.
```

O da revisão, sem os caminhos locais, as regras de só leitura e o limite de tamanho:

```text
Você é o avaliador de um desafio e não participou dele. Leia o enunciado e os critérios de
aceite, confira a entrega contra o repositório e procure erros. Não confie em nada só porque
está bem escrito.

Verifique em especial:
- afirmação que a fonte citada não sustenta, ou que é inferência apresentada como fato;
- motivo ou alternativa que nenhuma fonte diz e que deveria ser Needs Input;
- decisão arquitetural que faltou, ADR sobre algo que não pede ADR ou ADR que junta duas;
- divergência entre fontes que passou sem registro;
- no HLD e no C4, algo que não existe mais ou algo que existe e ficou de fora;
- contradição entre os documentos.

Para cada problema, diga o arquivo, o trecho, a evidência que você conferiu (comando, arquivo
e linha ou hash) e a gravidade: reprova um critério, erro factual ou melhoria. Depois, dê o
veredito de cada critério de aceite. Não invente problema para preencher lista.
```

## Onde a IA errou

**Juntou duas decisões em uma.** O mapeamento às cegas devolveu como um item só "REST e Sanctum", "S3 e sessão no Redis" e "interface de canais e SMS". O histórico separa esses pares. O S3 e a sessão foram tratados em mensagens diferentes (2021-08-10, 11:05 e 11:06) e implementados em commits diferentes (`1eec607` e `4e96d46`). Cada par virou duas ADRs: 005 e 006, 007 e 008, 010 e 011.

**Errou a data do PostgreSQL.** A data proposta era 2019-04-02, a da ata do kickoff, e o próprio agente admitiu que não tinha aberto o primeiro commit. O `c5c258b`, de 2019-04-01, já traz a conexão `pgsql` e o `postgres:11` no compose. A ata só registra que o banco já estava configurado. A [ADR-001](docs/adrs/ADR-001-postgresql-como-banco-de-dados.md) usa a data do commit e marca o motivo como Needs Input.

**Não viu uma divergência entre as fontes.** O agente escreveu que o motivo do schema por clínica estava na ata e "repetido" em `docs/ARQUITETURA.md`. O documento atribui ao advogado a orientação de separar por schema. Na ata, ele pede o isolamento "da forma mais forte que for viável", e quem escolhe a técnica é o time. A [ADR-003](docs/adrs/ADR-003-um-schema-postgresql-por-clinica.md) registra as duas versões e adota a ata.

**Tratou teste e limpeza como decisão de arquitetura.** A busca com Meilisearch e a remoção do canal de e-mail apareceram na lista de decisões. O Meilisearch foi um teste de duas semanas, revertido por inteiro (`a9de541`, `307e564` e `c99efbb`), e o e-mail já não era usado quando o código saiu (`5b4aca3`). Os dois estão nos descartados do [índice](docs/adrs/README.md), com a justificativa.

**Deu como cumprida uma condição que a fonte deixa em aberto.** A primeira versão da [ADR-012](docs/adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md) dizia que a criptografia "cumpriu a condição" para unificar os bancos e citava a ata de 2022-05-20. A ata diz que ainda faltava confirmar a conversão dos dados antigos em todos os schemas. Quem pegou foi a revisão sem viés. O texto agora separa o que entrou em produção do que ficou sem confirmação.

**Desenhou um fluxo que o código não faz.** No C3, toda chamada à API passava pela autenticação e pela identificação da clínica. Em `routes/api.php`, o login do app (`POST /v1/auth/token`) fica fora dos dois middlewares, e é o `AuthController` que acha a clínica pelo slug. A revisão também pegou esse, e o diagrama ganhou as duas setas que faltavam.

## Limites

- A aplicação não foi executada. O HLD e o C4 vêm da leitura do código.
- A infraestrutura de produção não está no repositório. O que o HLD diz sobre ela vem quase toda de mensagens e documentos de 2021 e 2022 e pode ter mudado.
- Os itens Needs Input dependem de alguém que estava na empresa na época.
