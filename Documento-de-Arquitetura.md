### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
05/09|0.1|Versão Inicial| Sabryna Sousa |

### 1. Introdução

Este documento tem como finalidade apresentar a arquitetura que será utilizada para a implementação do SiCAD. Ele exibirá diversos aspectos do sistema a nível arquitetural, tornando claro pra desenvolvedores e interessados os padrões a serem utilizados durante seu desenvolvimento.

### 2. Representação da Arquitetura

O _software_ será implementado utilizando o padrão MVC (_Model-View-Controller_).

![MVC](https://raw.githubusercontent.com/wiki/Desenho-2016/SiCAD/img/mvc.png)

Ele é constituído de três camadas:

**_Model_:** é responsável pela manipulação dos dados

**_View_:** é a camada que possui interação com usuário

**_Controller_:** ela faz a ligação entre as outras duas camadas, _model_ e _view_, respondendo a todas as requisições dos usuários

### 3. Metas e Restrições de Arquitetura

* O site deverá ser desenvolvido em _Ruby on Rails_ utilizando-se das seguintes versões: _Ruby_ versão 2.2.1 e _Rails_ versão 4.2.7
* A aplicação deverá ter disponibilidade de 24 horas
* A aplicação deverá ser responsiva

### 4. Visão de Casos de Uso

#### 4.1 Atores

Usuário: ele é o ator principal, que irá usufruir das funcionalidades do sistema

Administrador: é o ator responsável pela gerência do sistema

#### 4.2 Casos de Uso

O diagrama encontra-se no [Documento de Casos de Uso](https://github.com/Desenho-2016/SiCAD/wiki/Documento-de-caso-de-Uso)

#### 4.3 Especificação dos Casos de Uso

1. Efetuar _Login_
2. Cadastrar Usuário
3. Manter Disciplina
4. Confirmar Alterações
5. Projetar Comparativo de Notas
6. Cadastrar Notas
7. Comentar Disciplina
8. Avaliar Comentários
9. Excluir Usuário
10. Projetar Gráfico de Histórico de Disciplina

#### 5. Visão Lógica

#### 5.1 Diagrama de Classes

![Diagrama de Classes](https://raw.githubusercontent.com/wiki/Desenho-2016/SiCAD/img/DiagramadeClasses.png)