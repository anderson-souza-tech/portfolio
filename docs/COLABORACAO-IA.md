# Colaboração Claude + Codex (ChatGPT)

Claude e Codex não conversam diretamente. O ponto de encontro é o GitHub: os dois leem e
escrevem nos mesmos arquivos, PRs, labels e runs do Actions. O Anderson é quem autoriza merge,
deploy e aceite.

## Papéis

| Papel | Quem | Faz | Não faz |
|---|---|---|---|
| Implementador | Claude **ou** Codex (um por item) | Branch, código, testes, PR com checklist | Aprovar o próprio PR, fazer merge ou deploy |
| Revisor cruzado | O outro agente | Revisa o diff, reexecuta a validação, dá veredito com SHA | Reescrever o PR do implementador sem combinar |
| CI | GitHub Actions | Arquivos, build e `/health`; na `main` também publica a imagem e faz deploy | — |
| Decisor | Anderson | Merge, deploy, aceite, mudanças de settings | — |

## Labels

| Label | Significado |
|---|---|
| `claude` | O Claude está com o item (implementando). |
| `codex` | O Codex está com o item (implementando). |
| `needs-cross-review` | O PR está pronto e aguarda revisão do outro agente. Sai quando a revisão termina. |

Regra: um item tem **uma** label de agente por vez. Para trocar de dono, o Anderson muda a label.

## Fluxo de uma mudança

1. **Issue ou pedido** do Anderson define objetivo e critérios de aceite.
2. **Implementação:** o agente coloca a sua label, cria a branch (`feat/...` ou `fix/...`)
   e abre o PR preenchendo o template.
3. **CI:** o run precisa ficar verde no último commit. Se falhar, o implementador corrige.
4. **Revisão cruzada:** com `needs-cross-review`, o outro agente revisa.
   - Codex: comente `@codex review` no PR (requer a integração do Codex com o GitHub ativa).
   - Claude: peça a revisão do PR numa sessão do Claude informando o link do PR.
   O revisor registra o veredito (**aprovado / aprovado com ressalvas / mudanças necessárias**) e o
   SHA revisado. Se houver um novo commit depois da revisão, a revisão vale só até aquele SHA.
5. **Plano de deploy (antes do merge):** neste repositório o merge na `main` dispara deploy automático em produção.
   Por isso, sempre, inclusive para mudanças só de documentação, um agente escreve o plano **antes do merge** (imagem/SHA em execução,
   backup, passos, validação e rollback) e o outro revisa. O plano revisado é pré-requisito da
   autorização.
6. **Merge = janela de deploy:** só o Anderson faz o merge, depois de CI verde, revisão cruzada
   aprovada e plano de deploy revisado, numa janela que ele autoriza.
7. **Validação pós-deploy:** cada agente valida de forma independente e registra a evidência
   em `docs/validacoes/AAAA-MM-DD-portfolio-<assunto>.md` (copie o
   [TEMPLATE](validacoes/TEMPLATE.md)). Divergência entre as duas validações bloqueia o aceite.
8. **Aceite:** o Anderson marca o aceite funcional no registro de validação.

## Estados de uma mudança

`proposta → desenvolvimento → CI verde → revisão cruzada → plano de deploy revisado →
autorização → merge (dispara publicação/deploy) → deploy conferido → validação dupla → aceite`

Nenhum estado implica o seguinte. Em especial: merge ≠ deploy ≠ aceite.

## Evitar trabalho em conflito

- Antes de começar, liste PRs abertos e labels. Se o arquivo ou a branch já está com o outro agente,
  não mexa: comente no item.
- Não faça push na branch do outro agente. Sugestões vão em comentário de revisão.
- Não use `force-push` em branch com PR aberto e revisão em andamento.

## Fonte de verdade

- Regras para agentes: [AGENTS.md](../AGENTS.md) (o `CLAUDE.md` só importa esse arquivo).
- Contexto do projeto: [docs/contexto/](contexto/). Atualize no mesmo PR quando a mudança alterar o que está lá.
- Evidências de validação: [docs/validacoes/](validacoes/).

## Origem do padrão

O mesmo padrão vale para os repositórios do DEVSYSTEM (Consultas, Finanças, Portfólio e Salão). Mudanças no padrão em si devem ser replicadas nos demais.
