## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 06/05/2018 | 1.0 | Adicionando template | Marlon Mendes |

## Sumário
1. [Introdução](#1---introdução)
2. [Itens de configuração](#2---itens-de-configuração)
3. [Ferramentas](#3---ferramentas)
4. [Repositório de código](4---repositório-de-código)
    * 4.1. [Política de Commits](#41---política-de-commits)
    * 4.2. [Política de Branches](#42---política-de-branches)
    * 4.3. [Padrões para criação e uso das branches](#43---padrões-para-criação-e-uso-das-branches)
        * 4.3.1. [Padrões para Histórias de Usuário](#431-padrões-para-casos-de-uso)
        * 4.3.2. [Padrões para Correções e configuração](#432-padrões-para-histórias-de-usuário)
        * 4.3.3. [Padrões para Issues](#433-padrões-para-correções-e-configuração)
    * 4.4. [Política de aprovação](#44---política-de-aprovação)
5. [Repositório de documentação](#5---repositório-de-documentação)
    * 5.1. [Versionamento de documentos](#51---versionamento-de-documentos)
6. [Monitoramento e controle](#6---monitoramento-e-controle)
7. [Referências](#7---referências)

## 1 - Introdução

O objetivo deste plano é orientar contribuidores sobre como contribuir com o projeto, considerando todas as convenções e padrões internos a equipe bem como as ferramentas utilizadas no processo.

## 2 - Itens de configuração

Serão tratados como itens de configuração para este projeto o **código** e a **documentação** que o acompanha. Descrimina-se abaixo os itens de configuração para os quais faremos a manutenção e gerenciamento.
* **Documento**: Arquivo de texto contendo planejamentos, descrição do produto e projeto, relatos de reunião ou do fluxo de projeto.
* **Código**: Artefato composto por um conjunto de arquivos de texto, contendo código de uma ou mais linguagens de programação ou marcação.

## 3 - Ferramentas

|Ferramenta | Descrição de Uso|
|:----:|:---------:|
|Git| Ferramenta utilizada para controle de versões e gerenciamento do código produzido e da própria documentação inerente ao código|
|Github| Responsável pela hospedagem do código fonte, documentações, manuntenção de artefatos de requisitos e todos os outros artefatos do projeto |
|Docker| Utilizado para automatizar a configuração do ambiente de desenvolvimento, garantir que os desenvolvedores trabalhem em ambientes padronizados e eliminar problemas de compatibilidade |
|Travis CI| Ferramenta para auxiliar na integração contínua no repositório do GitHub |
|Code Climate| Ferramenta para verificação da qualidade estática de código |
| Telegram | Ferramenta de comunicação interna da equipe e monitoramento do status do repositório (builds, commits, issues etc) |
| Astah | Criação de diagramas utilizando UML, como Diagrama de Classe, por exemplo. |

## 4 - Repositório de código

### 4.1 - Política de Commits

As mensagens de commit devem ser escritas de forma objetiva, curta e utilizando o idioma inglês. A mensagem deve explicar brevemente o conteúdo do commit.

### 4.2 - Política de Branches

| Branch | Descrição |
|:----:|:---------:|
| master | Código que está em produção. |
| development | Código estável, e de desenvolvimento. Sua upstream é a `master`. Desenvolvimento de novas funcionalidades devem partir da branch `development` |
| feature_* | Branches que começam com o nome `feature_` são exclusivas para desenvolvimento de novas features. São branches criadas a partir da `development` |
| hotfix_* | Branches que começam com o nome `hotfix_` são exclusivas para correção de bugs encontrados na `master`. |

### 4.3 - Padrões para criação e uso das branches

#### 4.3.1 Padrões para Casos de Uso

#### 4.3.2 Padrões para Histórias de Usuário

#### 4.3.3 Padrões para Correções e configuração

#### 4.3.4 Padrões para Issues

### 4.4 - Política de aprovação

### 4.5 - Versionamento de código

## 5 - Repositório de documentação

### 5.1 - Versionamento de documentos

## 6 - Monitoramento e controle

## 7 - Referências
* PMI. *Um guia do conhecimento em gerenciamento de projetos.* Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013

* **PlataformaJogosUnB**. Plano de Gerenciamento de Configuração de Software. Disponível em <[https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o-de-Software](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o-de-Software)>
