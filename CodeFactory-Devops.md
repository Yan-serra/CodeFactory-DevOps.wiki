# CodeFactory Devops

## Projeto

Este projeto foi desenvolvido com o intuito de demonstrar práticas e uso direto da cultura DevOps numa empresa ficticia CodeFactory Solutions. Sua proposta é mostrar a adesão da cultura DevOps e o uso de versionamentos, colaboração, containers e a integração continua pode transforma o desenvolvimento de um projeto mais organizado e confiável, desde um projeto feito por apenas uma pessoa ou varias ao mesmo tempo

## Tecnologias usadas

Python
Git
GitHub
Pytest
Docker
GitHub Actions

## Roteiro do desenvolvimeto do projeto

Este projeto contém 6 branchs diferentes para organização e separação das responsabilidades de cada integrante.

### Branchs

* main ==> Versão principal do projeto (base)
* Desenvovimento ==> Integração das alterações da equipe antes de ir para a base.
* feature-Documentação ==> Documentação do projeto.
* feature-Melhorias/testes ==> Melhorias e testes para o código do projeto.
* feature-Docker ==> Configuração dos containers.
* feature-Ci ==> Integração continua.

Todas as alterações são feitas por PR (Pull Requests) e são enviadas para a branch "Desenvolvimento" onde passa por uma ultima verificação por todos os integrantes e dai pode ser um Merge para a branch Main (base).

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


     
