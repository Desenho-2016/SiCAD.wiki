### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
04/09|0.1|Versão Inicial| Sabryna Sousa |
05/09|0.2|Casos de Uso | Sabryna Sousa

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

**1. Efetuar _Login_ :** Este caso de uso é destinado ao administrador e aos usuários, para que efetuem _login_ e tenham acesso as funcionalidades do sistema. 

**2. Cadastrar Usuário:** Este caso de uso tem como funcionalidade o cadastro de novos usuários no SiCAD.

**3. Manter Disciplina:** Este caso de uso é destinado para a inclusão, edição e exclusão de novas disciplinas no sistema.

**4. Confirmar Alterações:** Este caso de uso é destinado ao administrador, para que o mesmo aprove qualquer alteração feita nas disciplinas do sistema.

**5. Projetar Comparativo de Notas:** Este caso de uso tem como funcionalidade a projeção das notas do usuário e as presentes no sistema.

**6. Cadastrar Notas:** Este caso de uso é destinado ao cadastro de notas nas disciplinas do sistema.

**7. Comentar Disciplina:** Este caso de uso é destinado aos usuários que querem deixar algum comentário nas disciplinas do sistema.

**8. Avaliar Comentários:** Este caso de uso é destinado ao administrador, que avalia os comentários feitos pelos usuários.

**9. Excluir Usuário:** Este caso de uso é destinado para a exclusão de um usuário do sistema, podendo ser feito tanto pelo próprio usuário, quanto pelo administrador.

**10. Projetar Gráfico de Histórico de Disciplina:** Este caso de uso tem como funcionalidade a visualização de um histórico de desempenho em determinada disciplina.

#### 5. Visão Lógica

#### 5.1 Diagrama de Classes

![Diagrama de Classes](https://raw.githubusercontent.com/wiki/Desenho-2016/SiCAD/img/DiagramadeClasses2.png)