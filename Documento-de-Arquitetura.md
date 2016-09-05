### 1. Introdução

Este documento tem como finalidade apresentar a arquitetura que será utilizada para a implementação do SiCAD. Ele exibirá diversos aspectos do sistema a nível arquitetural, tornando claro pra desenvolvedores e interessados os padrões a serem utilizados durante seu desenvolvimento.

### 2. Representação da Arquitetura

O _software_ será implementado utilizando o padrão MVC (_Model-View-Controller_).

Ele é constituído de três camadas:

_Model_: é responsável pela manipulação dos dados
_View_: é a camada que possui interação com usuário
_Controller_: ela faz a ligação entre as outras duas camadas, _model_ e _view_, respondendo a todas as requisições dos usuários

### 3. Metas e Restrições de Arquitetura

* O site deverá ser desenvolvido em _Ruby on Rails_ utilizando-se das seguintes versões: _Ruby_ versão 2.2.1 e _Rails_ versão 4.2.7
* A aplicação deverá ter disponibilidade de 24 horas
* A aplicação deverá ser responsiva

### 4. Visão de Casos de Uso


## Diagrama de Classes

![Diagrama de Classes](https://raw.githubusercontent.com/wiki/Desenho-2016/SiCAD/img/DiagramadeClasses.png)