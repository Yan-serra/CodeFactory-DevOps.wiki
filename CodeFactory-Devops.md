# CodeFactory Devops

## Projeto

Este projeto foi desenvolvido com o intuito de demonstrar práticas e uso direto da cultura DevOps numa empresa ficticia CodeFactory Solutions. Sua proposta é mostrar a adesão da cultura DevOps e o uso de versionamentos, colaboração, containers e a integração continua pode transforma o desenvolvimento de um projeto mais organizado e confiável, desde um projeto feito por apenas uma pessoa ou varias ao mesmo tempo    . Durante o desenvolvimento  do projeto, a equipe tomou a decisão  de fazer alterações nas tecnologias utilizadas, do Python  para uma aplicação web utilizando HTML, CSS e Java Script, essa alteração foi feita mantendo a cultura DevOps através de branchs, commits, Pull Requests e revisões de todas alterações feitas , também foi decidido utilizar o Jenkins como ferramenta de integração continua no lugar do GitHub Actions. 

## Tecnologias usadas

Java Script
HTML
CSS
Git
GitHub
Docker
Jenkins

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
├── Jenkinsfile
├── .dockerignore
├── .gitignore
└── README.md
```
## Roteiro do desenvolvimento do projeto

Este projeto contém  branchs diferentes para organização e separação das responsabilidades de cada integrante.

### Branchs

* main ==> Versão principal do projeto (base)
* Desenvovimento ==> Integração das alterações da equipe antes de ir para a base.
* feature-Documentação ==> Documentação do projeto.
* feature-Melhorias/testes ==> Melhorias e testes para o código do projeto.
* feature-docker-compose ==> Configuração dos containers.
* feature-Ci-jenkins ==> Integração continua.
* feature-Migracao-js ==> Migração da aplicação de Python para HTML, CSS e Java Scrpit.

Todas as alterações são feitas por PR (Pull Requests) e são enviadas para a branch "Desenvolvimento" onde passa por uma ultima verificação por todos os integrantes e dai pode ser um Merge para a branch Main (base).

## Migração de tecnologia

Durante o desenvolvimento do projeto a equipe optou por substituir a aplicação feita em Python por uma aplicação web em HTML, CSS e Java Script. Toda essa mudança foi feita com a criação da branch 'feature-Migracao-js'. Nesta branch foram removidos todos os arquivos removidos todos arquivos relacionados ao Python e adicionar os novos arquivos, depois de todas as alterações feitas foi realizado commit, push e Pull Request para a branch 'Desensenvolvimento' 

## Docker

O Docker foi utilizado para criar um ambiente padronizado para poder executar o projeto dentro dele. Sendo utilizado o container para instalar suas dependências necessárias para fazer os teste, reduzindo diferenças entre os ambientes de cada integrante, facilitando a aplicação de forma semelhante em diferentes computadores. Está configuração Docker é feita através dos arquivos: **Dockerfile e .dockerignore**.

### Executando com Docker Compose

Este projeto é uma aplicação web estática (HTML, CSS e JavaScript) containerizada com Nginx.

### Pré-requisitos
- Docker
- Docker Compose (já incluso no Docker Desktop)

### Build e execução
\`\`\`bash
docker compose up -d --build
\`\`\`

Acesse a aplicação em: http://localhost:8080

### Parar o container
\`\`\`bash
docker compose down
\`\`\`

### Estrutura do container
- Imagem base: nginx:alpine
- Serve os arquivos estáticos de `index.html` e `assets/`
- Porta exposta: 80 (mapeada para 8080 no host)

## Integração continua (CI)

Este projeto fez utilização do Jenkins para automatizar etapas do processo de integração continua. o Jenkins é responsável por executar a pipelione do projeto e auxiliar na cerificação das alterações realizadas pela equipe. A configuração da pipeline é armazenada no arquivo **Jenkinsfile**, onde a configuração da integração continua também fica versionada junto com o restante do projeto

### Pipeline faz:

* Download do código.
* Preparação do ambiente.
* execução dos testes e verificações.
* construção da imagem Docker

## Resumo

Cada integrante deste projeto trabalhou e desenvolveu sua respectiva função em sua branch própria, fez seus commitis referente as suas alterações no projeto e participaram na revisão de Pull Requests uns dos outros.  


     
