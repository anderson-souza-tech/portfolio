# AGENTS.md: instruções para agentes de IA (Claude e Codex)

Este arquivo vale para qualquer agente que trabalhe neste repositório: Claude (Claude Code) e
ChatGPT/Codex. O Codex lê `AGENTS.md` automaticamente e o Claude o recebe pelo `CLAUDE.md`.
O fluxo completo está em [docs/COLABORACAO-IA.md](docs/COLABORACAO-IA.md); o contexto do
projeto está em [docs/contexto/](docs/contexto/).

## Projeto

Portfólio DEVSYSTEM: site estático (HTML, CSS e JavaScript) servido por Nginx em container.
Repositório **público**: tudo o que entra aqui fica visível para qualquer pessoa.

## Atenção: merge na `main` = deploy em produção

O workflow `.github/workflows/pipeline.yml`, em todo push na `main` (inclusive merge de PR),
valida, publica a imagem e executa o job `deploy` no servidor de produção. Portanto:

- Nenhum agente faz merge ou push na `main`.
- O merge só acontece com autorização explícita do Anderson, CI verde, revisão cruzada aprovada
  e janela combinada, mesmo quando o PR muda só documentação.
- O plano de deploy (imagem/SHA em execução, backup, validação e rollback) é escrito e revisado
  **antes** do merge, porque o merge é o evento que dispara o deploy.
- Registre a imagem/SHA anterior antes do merge para permitir rollback.

## Regras obrigatórias

1. **Idioma:** escreva commits, PRs, comentários e documentação em português brasileiro.
2. **Um implementa, o outro revisa.** Quem abriu o PR não aprova o próprio PR. O outro agente
   revisa e registra a revisão no PR.
3. **Um agente por item.** Antes de começar, confira as labels do PR ou da issue:
   `claude` = o Claude está implementando; `codex` = o Codex está implementando.
   Se o item já tem a label do outro agente, não trabalhe nele: comente e aguarde o Anderson.
   Ao abrir o PR, coloque a sua label e `needs-cross-review`.
4. **O CI decide.** Não escreva "validado" sem um run verde do GitHub Actions no último commit
   do PR. Não desative, pule ou enfraqueça etapas do CI para obter verde.
5. **Merge ≠ deploy ≠ aceite.** Aqui o merge dispara o deploy, mas o deploy ainda precisa ser
   conferido (imagem/SHA em execução, home e `/health`) e o aceite é do Anderson. Registre em
   `docs/validacoes/`.
6. **Infra compartilhada:** não altere configuração do proxy reverso, de outros serviços do
   servidor ou dos secrets/variables do GitHub para uma mudança de conteúdo.
7. **Conteúdo público:** não publique dados de clientes, PII, credenciais, nomes de hosts internos,
   portas, caminhos de servidor ou informações da CL9. Descreva só o que é público e funciona.
8. **Segredos:** nunca versione `.env`, senhas, tokens ou chaves. Não imprima segredos em logs,
   PRs ou comentários.
9. **Evidência:** separe no PR o que foi confirmado, o que é hipótese e o que não foi verificado.
   Não diga que testou o que não testou.
10. **Contexto:** se a mudança altera o que está em `docs/contexto/`, atualize o arquivo no mesmo PR.

## Como validar localmente

```bash
docker build --tag devsystem:test .
docker run --detach --name devsystem-smoke -p 127.0.0.1:8089:80 devsystem:test
curl -fsS http://127.0.0.1:8089/health
docker rm --force devsystem-smoke
```

Confira também o site em desktop e em celular (360 px), navegação por teclado e o
`site/data/projects.json` coerente com o texto da página.

## Review guidelines

Ao revisar um PR (Codex via `@codex review`, ou Claude), verifique e comente:

- Segredos, PII, dados de cliente, hosts internos, portas ou caminhos de servidor no diff: bloqueante.
- Alteração em `.github/workflows/`, `deploy/` ou `nginx/` sem plano de rollback: bloqueante.
- Conteúdo que afirma algo não verificável ou não público: pedir ajuste.
- Quebra de responsividade, acessibilidade (teclado/contraste) ou links: pedir ajuste.
- Etapa do CI removida ou enfraquecida: bloqueante.
- Checklist do template incompleto: pedir ajuste.

Termine a revisão com um veredito: **aprovado**, **aprovado com ressalvas** ou **mudanças necessárias**,
e indique o SHA revisado. Lembre que o merge deste PR faz deploy em produção.
