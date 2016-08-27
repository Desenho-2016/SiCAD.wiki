## Documento de Visão
## Versão <1.2>
### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
19/08|1.0|Principais tópicos do documento|Nicácio Arruda
23/08|1.1|Complementação de tópicos e acréscimo de tabelas|Nicácio Arruda
26/08|1.2|Complementação de tópicos, correção de textos e correção do sumário|Nicácio Arruda
26/08|1.3|Finalização do documento|Nicácio Arruda
----


###Sumário
[1. Introdução](#1-introdução)

>[1.1 Propósito](#11-propósito)

>[1.2 Escopo](#12-escopo)

[2. Posicionamento](#2-posicionamento)

>[2.1 Oportunidade de Negócios](#21-oportunidade-de-negócios)

>[2.2 Instrução do Problema](#22-instrução-do-problema)

>[2.3 Instrução de Posição do Produto](#23-instrução-de-proposição-do-produto-1) 

[3. Descrições da Parte Envolvida e do Usuário](#3-descrições-da-parte-envolvida-e-do-usuário)

>[3.1 Resumo do Usuário](#31-resumo-do-usuário)

>[3.2 Resumo da Parte Envolvida](#32-resumo-da-parte-envolvida)

>[3.3 Ambiente do Usuário](#33-ambiente-do-usuário)

>[3.4 Perfis dos Envolvidos](#34-perfis-dos-envolvidas)

>>[3.4.1 Equipe de Planejamento, Controle e Execução do projeto](#341-equipe-de-planejamento,-controle-e-execução)

>[3.5 Perfis dos Usuários](#35-perfis-dos-usuários)

>[3.6 Principais Necessidades da Parte do Usuário](#36-principais-necessidades-da-parte-do-usuário)

[4. Visão Geral do Produto](#4-visão-geral-do-produto)

>[4.1 Perspectiva do Produto](#41-perspectiva-do-produto)

[5. Recursos do Produto](#5-recursos-do-produto)

[6. Restrições e Requisitos não funcionais](#6-restrições-e-requisitos-não-funcionais)

[7. Referências](#7-referências)

----

###1. Introdução
Este documento tem como objetivo a descrição das principais características do SiCAD, demonstrando o objetivo do software em questão, a fim de construir uma visão do produto a ser desenvolvido.

####1.1 Propósito
O sistema consiste num software que realiza  o monitoramento de desempenho de alunos da Universidade de Brasília. mais precisamente, os alunos situados no campus Gama.
Este sistema se propõe a oferecer ferramentas que auxiliem o aluno no planejamento de seus estudos, bem como no monitoramento de seu rendimento acadêmico.
 
####1.2 Escopo
Os alunos da Universidade de Brasília, campus Gama, tem a necessidade de receber informações sobre as disciplinas que cursam ou que pretendem cursar, dentre as informações que necessitam, destacam-se, as notas obtidas pelos alunos dos semestres anteriores, métodos de avaliação e os níveis de dificuldade das provas. Normalmente os alunos trocam essas informações entre si conversando, porém muitos alunos não conseguem ter acesso a essas informações. 
Pensando nisso a equipe de desenvolvimento do projeto SiCAD pretende desenvolver um software para suprir essa demanda de informações,  essa divulgação acontecerá através de um web-site colaborativo, onde os alunos poderão contribuir com seus colegas e comparar seu desempenho com os demais.
	 	 	
###2. Posicionamento 

####2.1 Oportunidade de Negócios
A Universidade de Brasília, depreende muitos recursos na manutenção de seus cursos e de seus alunos. Entretanto, muitos alunos tem desistido dos cursos, outros tem sido desligados por baixo rendimento acadêmico ou até mesmo não conseguir cumprir a quantidade de créditos necessária por ano. Esta realidade está presente em toda universidade, inclusive nos campus descentralizados, como no Campus Gama. Os alunos frequentemente tem baixo rendimento quando não tomam conhecimento do nível de dificuldade da disciplina, e do método de avaliação aplicado. 

A divulgação de informações de desempenho dos alunos nas disciplinas, como por exemplo, média geral, média por prova, pode auxiliar os alunos a se prepararem para as avaliações, visto que saberão o nível de dificuldade das avaliações.

Um sistema de compartilhamento dessas informações pode auxiliar os alunos que pretendem se matricular nas disciplinas e pode melhorar o alcance das informações a todos os alunos interessados.
  

####2.2 Instrução do Problema
              
| O problema de         | Falta de uma ferramenta para compartilhamento e visualização de informações             |
|-----------------------|-----------------------------------------------------------------------------------------|
| Afeta                 | Alunos que não tiveram acesso as informações                                            |
| Cujo impacto é        | Diminuição no rendimento acadêmico e possível  desligamento ou abandono da universidade |
| Uma boa solução seria | Um sistema de Pcompartihamento e divulgação do desempenho dos alunos                    |
######_Tabela 1: Descrição do problema._


####2.3 Instrução de Posição do Produto 

| Para                  | Alunos da Universidade de Brasília Campus Gama                                              |
|-----------------------|---------------------------------------------------------------------------------------------|
| Que                   | Necessitam de uma ferramenta para compartilhar informações             |
| O SiCAD | Contém uma solução para o campartilhamento colaborativo de informações      |
| Que                   | Motiva os alunos a compartilhar as informações sobre as disciplinas e notas |
| Diferente de          |                                                                                             |
| Nosso produto         | É um produto que visa aprimorar o rendimento acadêmico  dos alunos                          |

######_Tabela 2: Sentença de posição do produto._

###3. Descrições da Parte Envolvida e do Usuário

####3.1 Resumo do Usuário


| Nome  | Descrição                                                                         |
|-------|-----------------------------------------------------------------------------------|
| Aluno | Aluno que deseja compartilhar e receber informações e experiência obtida nas disciplinas |

######_Tabela 3: Resumo dos usuários._

####3.2 Resumo da Parte Envolvida 

| Nome                              | Descrição                                                                                                                      |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Equipe de Planejamento e Execução | Equipe formada por quatro estudantes da disciplina Desenho de Software,  ministrada no campus Gama da Universidade de Brasília ||

######_Tabela 4: Resumo da parte envolvida._

####3.3  Ambiente do Usuário

Sistema será usado em qualquer dispositivo que possua conexão com a internet, além de um browser. Dentro desse contexto, enquadram-se Computadores, Notebooks, SmartFones, Tablets, entre outros.

####3.4 Perfis dos Envolvidos

3.4.1 Equipe de Planejamento, Controle e Execução do projeto

| Representantes    | Nicácio Arruda Bezerra Neto Ruan Herculano Nawe Sabryna de Sousa Pedro Sales                                                                                                                                                                                                                                                                                                                                                                                 |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição         | Equipe responsável pelo Planejamento, Controle e Execução do projeto                                                                                                                                                                                                                                                                                                                                                                                         |
| Tipo              | Estudantes da Universidade de Brasília na Unidade Gama da disciplina de Desenho de Software.                                                                                                                                                                                                                                                                                                                                                                 |
| Responsabilidades | Identificação das necessidades Definição dos objetivos Estudos de viabilidade Busca de alternativas Identificação de restrições, premissas e riscos Definição do escopo do projeto e atividades Elaboração de documentos/artefatos  Cumprimento das atividades planejadas Monitoramento e controle das atividades Adaptação dos planos às mudanças Entrega de produtos intermediários Verificação da qualidade do projeto Entrega do resultado/produto final |
| Envolvimento      | Alto             

######_Tabela 5: Perfil da Equipe de Planejamento, Controle e Execução do projeto._

####3.5 Perfis dos Usuários

| Representantes    | Alunos da Universidade de Brasília Campus Gama                                                                                                   |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição         | Alunos da Universidade que desejam compartilhar e receber informações sobre as disciplinas, bem como comparar seu desempenho com os outros alunos | 
| Tipo              | Qualquer aluno da Universidade de Brasília, campus Gama                                                                                          |
| Responsabilidades | Utilizar o software de forma adequada, colaborar com informações verídicas, entrar em contato com a equipe de planejamento, controle e execução em caso de dúvidas ou problemas, avaliar o software. |
| Envolvimento      | Baixo    

######_Tabela 6: Perfil dos Usuários._

####3.6 Principais Necessidades da Parte do Usuário
| Necessidade                                                  | Prioridade | Solução atual                                         | Solução proposta                                                                                                   |
|--------------------------------------------------------------|------------|-------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Compartilhar notas                                           | Alta       | Outras formas de compartilhamento                     | Web-Site que permite o compartilhamento de notas                                                                   |
| Visualizar desempenho geral dos alunos numa disciplina       | Alta       | Perguntar aos alunos que já cursaram a disciplina     | Web-Site que permite a inclusão de notas e disponibiliza a visualização de gráficos de desempenho                  |
| Comparar  desempenho obtido com a média de desempemnho geral | Média      | Perguntar aos alunos e colegas e realizar a comparção | Web-Site que possui ferramenta específica de comparação, e apresenta os resultados em forma de gráficos intuitivos |
######_Tabela 7: Principais necessidades da parte do usuário._

####3.7 Alternativas e Concorrência

###4. Visão Geral do Produto 
####4.1 Perspectiva do Produto
O produto consiste num web-site que visa auxiliar estudantes a compartilharem informações a respeito das matérias que cursam. A princípio, as informações prestadas ditam apenas sobre o desempenho nas disciplinas ministradas, e com essas informações o web-site fornecerá diversas ferramentas de comparação dos resultados obtidos.



###5. Recursos do Produto 

O sistema possuirá funcionalidades de login e criação de perfil de usuários e de administradores.

O sistema possuirá ferramentas de monitoramento de desempenho que se basearão nas notas que o aluno obtiver nas disciplinas, e a visualização destes resultados será efetuada através de tabelas e gráficos de desempenho. 

Os gráficos de desempenho farão a comparação dos resultados obtidos por todos os alunos que compartilharem essas informações, e esses gráficos serão separados por semestre. 
 

###6. Restrições e Requisitos não funcionais 
Estes requisitos encontram-se no [Documento de Especificações Suplementares](https://github.com/Desenho-2016/Desenho/wiki/Especifica%C3%A7%C3%B5es-Suplementares)

###7. Referências do Documento

IBM Knowledge Center: Gerenciando e Compondo os Requisitos - Trabalhando no Web Client - Definindo Requisitos - Documento de Visão / Rational Team Concert. Disponível em: http://www.ibm.com/support/knowledgecenter/SSCP65_4.0.7/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html?lang=pt-br. Acessado em: 22/08/2016 - 14:46


