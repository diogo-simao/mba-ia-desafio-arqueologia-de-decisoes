# ADR-010: Anexos no S3 com URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, com Thiago Fonseca e Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-infraestrutura-de-producao-na-aws.md)
  - relates to [ADR-011](ADR-011-sessoes-no-redis.md)

## Contexto e problema

Os exames enviados pela recepção ficavam no disco local do servidor (`33e9bfb`). Quando subiu a segunda instância da aplicação, o upload caía numa máquina e o download na outra. O anexo abria "uma vez sim uma vez não" e dava 404 (Slack #arquitetura, 2021-08-10 09:12 a 10:45).

## Opções consideradas

- **Voltar a uma instância só:** adotada apenas como paliativo, até resolver (10:50 e 10:51).
- **S3 com download por URL pré-assinada:** adotada.

**Needs Input:** o Rafael anunciou a solução cerca de 20 minutos depois do diagnóstico, e a conversa não traz outras. Falta saber se foram avaliados um disco compartilhado entre as instâncias ou o download passando pela aplicação.

## Decisão

Guardar os anexos no S3, num bucket com acesso público bloqueado e criptografia. O download usa uma URL pré-assinada que expira em poucos minutos, para o arquivo nunca ficar público (11:05 e 11:08). No código, a validade é de 10 minutos (`app/Anexos/ArmazenamentoAnexos.php`).

## Consequências

### Positivas

- Upload e download funcionam alternando instâncias, e a segunda instância voltou (2021-08-18 08:50 e 10:02).

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos e atualizar o caminho de cada um no banco (2021-08-12 11:40, 2021-08-18 08:50, `220dd2e`).
- O ambiente de desenvolvimento passou a precisar de um S3 local (`72295a3`).
- A aplicação confere o login e redireciona para a URL do S3 (`1eec607`). A partir daí, quem tiver a URL abre o arquivo sem login, até ela expirar.

## Lacunas e divergências

As fontes não divergem. A lacuna está em "Opções consideradas".

## Evidências

- **Commits:** `33e9bfb`, `72295a3`, `1eec607`, `220dd2e`, `6ac7756`, `d7a7363` (remove o disco local e o comando de cópia).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido em `d7a7363`).
- **Rastros:** [Slack #arquitetura](../../contexto/slack/arquitetura.md).
