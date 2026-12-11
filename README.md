# DevSystem Portfolio

Portfólio técnico de Anderson Souza, publicado em uma VPS Ubuntu com Docker, Nginx, Traefik, HTTPS automático e pipeline CI/CD pelo GitHub Actions.

- Site: [devsystem.tech](https://devsystem.tech)
- GitHub: [anderson-souza-tech/portfolio](https://github.com/anderson-souza-tech/portfolio)
- Status: em produção

## Sobre o projeto

O DevSystem é um portfólio estático desenvolvido com HTML, CSS e JavaScript. O conteúdo é servido pelo Nginx dentro de um container Docker. A seção de projetos apresenta aplicações reais da DevSystem, incluindo o DevSystem Finanças.

Quando uma alteração é aprovada e enviada para a branch `main`, o GitHub Actions valida o projeto, publica a imagem no GitHub Container Registry e atualiza automaticamente o container na VPS.

## Arquitetura atual

```text
Visitante
   | HTTPS
   v
Traefik na VPS
   | rede Docker proxy
   v
Container devsystem-portfolio
   |
   v
Nginx -> HTML, CSS, JavaScript e imagens
```

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Interface | HTML, CSS e JavaScript | Conteúdo, design, responsividade e animações |
| Servidor web | Nginx | Arquivos estáticos, cache, headers e health check |
| Empacotamento | Docker | Imagem reproduzível do site |
| Registry | GitHub Container Registry | Armazenamento das imagens publicadas |
| CI/CD | GitHub Actions | Validação, publicação e implantação |
| Proxy reverso | Traefik | Domínio, roteamento e HTTPS |
| Infraestrutura | VPS Ubuntu | Execução dos containers |

## Estrutura do repositório

```text
portfolio/
├── .github/workflows/pipeline.yml
├── deploy/docker-compose.prod.yml
├── nginx/default.conf
├── site/
│   ├── assets/
│   │   ├── anderson-souza.jpeg
│   │   └── favicon.svg
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── backend/                 # arquitetura anterior/laboratório
├── db-init/                 # arquitetura anterior/laboratório
├── frontend/                # arquitetura anterior/laboratório
├── k8s/                     # laboratório Kubernetes
├── .dockerignore
├── .env.example
├── .gitignore
├── docker-compose.yml
├── docker-stack.yml
├── Dockerfile
└── README.md
```

## Arquivos utilizados em produção

| Arquivo | Finalidade |
|---|---|
| `site/index.html` | Estrutura, textos, links e seções da página |
| `site/styles.css` | Cores, layout, responsividade e animações |
| `site/app.js` | Menu móvel e exibição dos elementos durante a rolagem |
| `site/assets/` | Fotografia e favicon |
| `nginx/default.conf` | Configuração do Nginx, cache, segurança e `/health` |
| `Dockerfile` | Construção da imagem do site |
| `deploy/docker-compose.prod.yml` | Execução na VPS e integração com o Traefik |
| `.github/workflows/pipeline.yml` | Pipeline de CI/CD |

## Documentação operacional

O guia completo de operação da VPS, Docker, Nginx, Traefik, SSL, rollback e diagnóstico está em [`docs/OPERACAO-VPS.md`](docs/OPERACAO-VPS.md).

## Executar localmente com Docker

```bash
docker build -t devsystem-portfolio:local .
docker run --rm -d \
  --name devsystem-portfolio-local \
  -p 8080:80 \
  devsystem-portfolio:local
```

Acesse `http://localhost:8080` e valide:

```bash
curl http://127.0.0.1:8080/health
docker logs devsystem-portfolio-local
```

Para encerrar:

```bash
docker stop devsystem-portfolio-local
```

## Manutenção do conteúdo

| Alteração | Arquivo principal |
|---|---|
| Textos, links ou seções | `site/index.html` |
| Cores, fontes e espaçamento | `site/styles.css` |
| Menu ou animações | `site/app.js` |
| Foto ou favicon | `site/assets/` |
| Cache, headers ou health check | `nginx/default.conf` |
| Domínio e regras do Traefik | `deploy/docker-compose.prod.yml` |
| Processo de CI/CD | `.github/workflows/pipeline.yml` |

## Fluxo recomendado para alterações

Atualize a branch principal e crie uma branch para a mudança:

```bash
git switch main
git pull --ff-only origin main
git switch -c feat/nome-da-alteracao
```

Depois de editar e testar:

```bash
git status
git diff
git add .
git commit -m "feat: descreva a alteração"
git push -u origin HEAD
```

Abra um pull request para a branch `main`. Pull requests executam somente a validação. Após o merge, a pipeline publica a imagem e atualiza a VPS automaticamente.

## Pipeline CI/CD

O workflow `.github/workflows/pipeline.yml` possui três jobs.

### Validar e testar container

- confirma a existência dos arquivos essenciais;
- constrói a imagem Docker;
- inicia um container temporário;
- testa o endpoint `/health`;
- remove o container de teste.

### Publicar imagem no GHCR

- autentica no GitHub Container Registry;
- publica as tags `latest` e o SHA do commit;
- registra a origem e a revisão da imagem.

### Implantar no servidor

- configura o acesso SSH;
- envia o Compose de produção para `/opt/devsystem`;
- autentica a VPS no GHCR;
- baixa a nova imagem;
- atualiza o container;
- verifica o endpoint `/health`.

## Secrets e variáveis

Configure em **Settings > Secrets and variables > Actions**:

| Secret | Conteúdo |
|---|---|
| `DEPLOY_HOST` | IP ou domínio da VPS |
| `DEPLOY_USER` | Usuário SSH autorizado a executar Docker |
| `DEPLOY_SSH_KEY` | Chave SSH privada exclusiva para deploy |
| `DEPLOY_KNOWN_HOSTS` | Identidade pública do servidor SSH |
| `GHCR_USERNAME` | Usuário autorizado a baixar a imagem |
| `GHCR_READ_TOKEN` | Token com permissão `read:packages` |

| Variable opcional | Padrão | Finalidade |
|---|---:|---|
| `DEPLOY_PORT` | porta SSH do servidor (não é a 22; valor só na variável) | Porta SSH |
| `DEPLOY_PATH` | `/opt/devsystem` | Diretório operacional na VPS |
| `HTTP_PORT` | `8080` | Porta local usada no health check |

Nunca adicione chaves, tokens, senhas ou o conteúdo real dos secrets ao repositório.

## Produção

O arquivo `deploy/docker-compose.prod.yml`:

- exige a variável `IMAGE_NAME`;
- reinicia o container automaticamente;
- publica a aplicação apenas em `127.0.0.1:8080` para diagnóstico local;
- conecta o container à rede externa `proxy`;
- configura o Traefik para `devsystem.tech` e `www.devsystem.tech`;
- utiliza o resolvedor `letsencrypt`;
- impede elevação de privilégios com `no-new-privileges`.

Comandos úteis na VPS:

```bash
cd /opt/devsystem
docker compose ps
docker compose logs --tail=100
curl http://127.0.0.1:8080/health
docker inspect devsystem-portfolio --format '{{json .State.Health}}'
```

## DevSystem AI

O portfólio inclui um Harness local em modo somente leitura. Ele usa `site/data/projects.json` como base de conhecimento e responde perguntas sobre projetos, tecnologias, arquitetura, CI/CD e AI Harness sem acesso ao servidor, banco de dados ou credenciais.

Nesta etapa não há dependência de API externa nem custo de inferência. A estrutura permite futura integração com um provedor de IA mantendo o mesmo princípio de acesso controlado.

## Projetos apresentados

- **DevSystem Portfolio** — portfólio com Docker, Nginx, Traefik e CI/CD.
- **DevSystem Finanças** — aplicação em PHP 8.3 e MariaDB com contas fixas/parceladas, dashboard, relatórios, persistência, CI/CD e AI Harness em modo somente leitura.
- **Agenda Médica Familiar** - aplicação PHP/Apache/MariaDB com calendário, histórico, controle de acesso e lembretes D-3 por e-mail. Case público sem dados médicos, nomes de familiares, links para o sistema ou repositório privado.

## Metodologia Design First

Adotamos o fluxo: ideia - projeto lógico - protótipo - aprovação - desenvolvimento - testes - implantação - documentação.

Os fluxos e protótipos são produzidos com Figma, decisões e procedimentos documentados no Notion, e o código versionado no GitHub. A publicação de cases técnicos não inclui credenciais, detalhes pessoais ou dados médicos de aplicações privadas.

A seção pública de projetos usa informações não sensíveis em `site/index.html` e `site/data/projects.json`. A base do assistente também possui fallback em `site/app.js`; manter as duas fontes sincronizadas ao incluir ou atualizar projetos.

## Tecnologias demonstradas

- HTML5, CSS3 e JavaScript
- Nginx
- Docker e Docker Compose
- Traefik e Let's Encrypt
- GitHub Actions e GitHub Container Registry
- Linux e SSH
- PHP 8.3, Apache e MariaDB
- AI Harness com consultas controladas em modo somente leitura
- Docker Swarm e Kubernetes em laboratório

## Autor

**Anderson Souza**

- [LinkedIn](https://www.linkedin.com/in/andersouza-ti)
- [GitHub](https://github.com/anderson-souza-tech)
- [DevSystem](https://devsystem.tech)
