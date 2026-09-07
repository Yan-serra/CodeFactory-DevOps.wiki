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


## Roteiro do desenvolvimento do projeto

Este projeto contém  branchs diferentes para organização e separação das responsabilidades de cada integrante.

### Branchs

* main ==> Versão principal do projeto (base)
* Desenvovimento ==> Integração das alterações da equipe antes de ir para a base.
* feature-Documentação ==> Documentação do projeto.
* feature-Melhorias/testes ==> Melhorias e testes para o código do projeto.
* feature-docker-compose ==> Configuração dos containers.
* feature-Ci ==> Integração continua.
* feature-Migracao-js

Todas as alterações são feitas por PR (Pull Requests) e são enviadas para a branch "Desenvolvimento" onde passa por uma ultima verificação por todos os integrantes e dai pode ser um Merge para a branch Main (base).

## Migração de tecnologia

Durante o desenvolvimento do projeto a equipe optou por substituir a aplicação feita em Python por uma aplicação web em HTML, CSS e Java Script. Toda essa mudança foi feita com a criação da branch 'feature-Migracao-js'. Nesta branch foram removidos todos os arquivos removidos todos arquivos relacionados ao Python e adicionar os novos arquivos, depois de todas as alterações feitas foi realizado commit, push e Pull Request para a branch 'Desensenvolvimento' 

## Docker

O Docker foi utilizado para criar um ambiente padronizado para poder executar o projeto dentro dele. Sendo utilizado o container para instalar suas dependências necessárias para fazer os teste, reduzindo diferenças entre os ambientes de cada integrante.

## Integração continua (CI)

Este projeto fez utilização do GitHub Actions para otimizar tarefas pós alteração no repositório.

### Pipeline faz:

* Download do código.
* Configuração do python.
* Instala as dependências.
* executa testes.
* construção da imagem Docker

## Resumo

Cada integrante deste projeto trabalhou e desenvolveu sua respectiva função em sua branch própria, fez seus commitis referente as suas alterações no projeto e participaram na revisão de Pull Requests uns dos outros.  


     
