# Contexto: Portfólio DEVSYSTEM

> Versão sanitizada do contexto 11 do projeto DEVSYSTEM (08/12/2026). Repositório público: sem
> segredos, sem hosts, portas ou caminhos de servidor e sem links privados. É histórico
> registrado, não leitura atual: confirme antes de agir.

**Tipo:** site e repositório. **Estado:** ativo no GitHub; a versão em produção deve ser conferida
pela imagem/SHA em execução.

## Arquitetura

- Site estático HTML/CSS/JS servido por Nginx em container, atrás de um proxy reverso com HTTPS
  compartilhado com outras aplicações.
- Conteúdo e dataset de projetos versionados em `site/` (`site/data/projects.json`).
- Sem banco de dados no desenho atual. Pastas e propostas antigas (backend/frontend/k8s) não
  comprovam uso em produção.

## Pipeline (`.github/workflows/pipeline.yml`)

| Evento | O que roda |
|---|---|
| Pull request para `main` | Arquivos obrigatórios, build da imagem e `/health` |
| Push/merge na `main` | O mesmo + publicação de imagem nos registries + **deploy em produção** por SSH/Compose + verificação interna |

Um run verde do deploy não substitui a conferência da imagem em execução e das rotas públicas.

## Histórico

- PR #8 (identidade) e PR #10 (case sanitizado de Consultas e Design First) mesclados.
- PR #9 segue em rascunho com escopo sobreposto ao #10: comparar o delta antes de reaproveitar
  ou encerrar.

## Próxima entrega e aceite

- Conferir SHA, run do pipeline e imagem em execução.
- Validar home e `/health`, navegação, JavaScript, responsividade, acessibilidade, SEO, links e
  coerência entre conteúdo e dataset.
- Guardar imagem/SHA anterior para rollback autorizado, sem alterar o proxy compartilhado.
- Aceite: SHA documentado, render em desktop e celular e rotas públicas conferidas ou marcadas
  como não testadas.

## Regras de conteúdo

Não incluir dados de atendimento, PII, credenciais ou informações de clientes. A classificação
de projetos no JSON é uma afirmação do site, não auditoria operacional.
