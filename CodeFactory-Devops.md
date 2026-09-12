# CodeFactory Devops

## Projeto

Este projeto foi desenvolvido com o intuito de demonstrar práticas e o uso direto da cultura DevOps em uma empresa fictícia chamada CodeFactory Solutions.

A proposta é mostrar como o uso de versionamento, colaboração, containers e Integração Contínua pode tornar o desenvolvimento de um projeto mais organizado e confiável, tanto para projetos desenvolvidos por uma pessoa quanto por várias pessoas ao mesmo tempo.

Durante o desenvolvimento do projeto, a equipe decidiu realizar uma mudança de tecnologia, migrando a aplicação inicialmente feita em Python para uma aplicação Web utilizando HTML, CSS e JavaScript.

Essa alteração foi realizada mantendo o fluxo DevOps através de branches, commits, Pull Requests e revisões das alterações. Também foi decidido utilizar o Jenkins como ferramenta de Integração Contínua no lugar do GitHub Actions.Actions. 

## Tecnologias usadas

- JavaScript
- HTML
- CSS
- Git
- GitHub
- Docker
- Docker Compose
- Jenkins

## Estrutura do projeto

A estrutura atual do projeto é organizada da seguinte forma:
```text
CodeFactory-DevOps/
├── assets/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
├── index.html
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── .dockerignore
├── .gitignore
└── README.md
```
## Roteiro do desenvolvimento do projeto

Este projeto contém  branches diferentes para organização e separação das responsabilidades de cada integrante.

### Branches

* `main` ==> Versão principal do projeto.
* `Desenvolvimento` ==> Integração das alterações da equipe antes de ir para a branch principal.
* `feature-Documentacao` ==> Documentação do projeto.
* `feature-Melhorias-testes` ==> Melhorias e testes do projeto.
* `feature-docker-compose` ==> Configuração dos containers.
* `feature-ci-jenkins` ==> Integração Contínua utilizando Jenkins.
* `feature-Migracao-js` ==> Migração da aplicação de Python para HTML, CSS e JavaScript.

Todas as alterações são feitas por PR (Pull Requests) e são enviadas para a branch "Desenvolvimento" onde passa por uma ultima verificação por todos os integrantes e dai pode ser um Merge para a branch Main (base).

## Migração de tecnologia

Durante o desenvolvimento do projeto a equipe optou por substituir a aplicação feita em Python por uma aplicação web em HTML, CSS e Java Script. Toda essa mudança foi feita com a criação da branch 'feature-Migracao-js'. Nesta branch foram removidos todos os arquivos removidos todos arquivos relacionados ao Python e adicionar os novos arquivos, depois de todas as alterações feitas foi realizado commit, push e Pull Request para a branch 'Desensenvolvimento' 

## Docker

O Docker foi utilizado para criar um ambiente padronizado para executar a aplicação.
O projeto utiliza um container com Nginx para disponibilizar os arquivos HTML, CSS e JavaScript, reduzindo diferenças entre os ambientes dos integrantes e facilitando a execução da aplicação em diferentes computadores.A configuração do Docker é feita através dos arquivos `Dockerfile`, `docker-compose.yml` e `.dockerignore`.

### Executando com Docker Compose

Este projeto é uma aplicação web estática (HTML, CSS e JavaScript) containerizada com Nginx.

### Pré-requisitos

- Docker
- Docker Compose

### Build e execução

```bash
docker compose up -d --build
```

Acesse a aplicação em:

```text
http://localhost:8081
```

### Parar o container

```bash
docker compose down
```

### Estrutura do container

- Imagem base: `nginx:alpine`
- Serve os arquivos estáticos de `index.html` e `assets/`
- Porta interna: `80`
- Porta utilizada no host: `8081`

## Integração continua (CI)

Este projeto utiliza o Jenkins para automatizar etapas do processo de Integração Contínua. O Jenkins é responsável por executar a pipeline do projeto e auxiliar na verificação das alterações realizadas pela equipe.
A configuração da pipeline é armazenada no arquivo `Jenkinsfile`, mantendo a Integração Contínua versionada junto com o restante do projeto.


### Pipeline faz:

* Download do código do repositório.
* Validação da estrutura do projeto.
* Construção e execução da aplicação com Docker Compose.
* Verificação dos containers.
* Teste de conexão HTTP com a aplicação.
* Encerramento dos containers após a execução.

## Revisão de Pull Requests

Os Pull Requests são utilizados para revisar as alterações antes de serem integradas à branch `Desenvolvimento`. Caso sejam encontrados problemas durante a revisão, o Pull Request pode receber uma solicitação de alterações.
Após as correções, novas alterações são enviadas para a branch e passam por uma nova revisão antes da aprovação e do merge.Esse processo ajuda a demonstrar a colaboração entre os integrantes e evita que alterações sejam integradas diretamente à versão principal sem verificação.

## Resumo

Cada integrante deste projeto trabalhou em sua respectiva responsabilidade utilizando uma branch própria. As alterações foram registradas através de commits e enviadas por Pull Requests.
Os integrantes também participaram da revisão das alterações realizadas por outros membros da equipe antes da integração na branch `Desenvolvimento`. O projeto utiliza Docker para padronizar o ambiente de execução e Jenkins para automatizar etapas da Integração Contínua. Após as verificações finais, as alterações são integradas na branch `main`.  


     
