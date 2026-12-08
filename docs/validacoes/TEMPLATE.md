# Validação: <assunto>

> Copie para `docs/validacoes/AAAA-MM-DD-portfolio-<assunto>.md`. Sem segredos e sem dados reais.

| Campo | Valor |
|---|---|
| Data / hora | <!-- AAAA-MM-DD HH:MM (America/Sao_Paulo) --> |
| PR(s) | <!-- #n --> |
| SHA / imagem | <!-- commit e tag/digest --> |
| Ambiente | <!-- homologação isolada / produção --> |
| Compose e perfis | <!-- arquivos e perfis ativos --> |
| Dados | <!-- nenhum dado de cliente, PII ou credencial no site --> |
| Autorização | <!-- Anderson, data, escopo --> |

## Plano (preparado por um agente, revisado pelo outro)

- Backup: <!-- dump, data e restauração testada onde --> 
- Passos: <!-- -->
- Critérios de sucesso: <!-- -->
- Rollback: <!-- voltar à imagem anterior; o que fazer com migrações -->
- Revisão do plano: <!-- agente, veredito, data -->

## Validação 1: Claude

| Verificação | Comando | Resultado | OK? |
|---|---|---|---|
| Home e /health | | | |
| Navegação e JavaScript | | | |
| Celular (360 px) e desktop | | | |
| Acessibilidade (teclado/contraste) | | | |
| Imagem/SHA em execução | | | |

## Validação 2: Codex

| Verificação | Comando | Resultado | OK? |
|---|---|---|---|
| Home e /health | | | |
| Navegação e JavaScript | | | |
| Celular (360 px) e desktop | | | |
| Acessibilidade (teclado/contraste) | | | |
| Imagem/SHA em execução | | | |

## Divergências

<!-- Diferenças entre as duas validações. Qualquer divergência aberta bloqueia o aceite. -->

## Resultado

- Estado: <!-- validado | validado com ressalvas | reprovado | rollback executado -->
- Pendências: <!-- -->
- Aceite funcional (Anderson): <!-- sim/não, data -->
