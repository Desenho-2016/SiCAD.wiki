
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
26/08|1.0|Principais tópicos do documento|Nicácio Arruda
28/08|1.1|Acréscimo de tópicos           |Nicácio Arruda
----

### Introdução
Este documento tem a finalidade de documentar todos os requisitos do SICAD que não estão presentes no documento de casos de uso.

### Funcionalidade


#### Segurança
* Todos os cenários de utilização requerem autenticação do usuário.

### Usabilidade


#### Fatores Humanos
* Cores que frequentemente são associadas a formas comuns de daltonismo não devem ser utilizadas
* A fluidez do sistema é um ponto primordial na utilização, o usuário não quer ter problemas com travamentos, e deseja ter uma experiencia positiva durante o uso. 
* O tempo de resposta de uma requisição há um administrador do sistema, para a funcionalidade de edição de disciplinas não deve ser superior a  dois dias.


### Confiabilidade
O sistema não deve possibilitar a inclusão e a publicação de informações de natureza caluniosa, que venham causar danos morais ou danos a imagem e reputação das pessoas. Para que esse tipo de informação não seja compartilhada no sistema, um administrador do sistema realizará avaliação as informações prestadas pelos usuários do sistema.

As informações prestadas no sistema não serão imputadas a quaisquer usuários. Toda informação será disponibilizada anônimamente.


#### Desempenho


### Manutenibilidade
* O desenvolvimento do código do sistema deve seguir as regras da folha de estilo, 

#### Adaptabilidade
* O sistema deve ser flexível para mudanças de padrões


#### Facilidade de configuração
O sistema irá se reconfigurar de acordo com a plataforma utilizada pelo usuário. No caso de dispositivos móveis, o web-site terá suas dimensões configuradas para o melhor ajuste sobre a tela do dispositivo.

#### Restrições de Implementação
A equipe de desenvolvimento do projeto SiCAD projetou uma solução utilizando a tecnologia RubyonRails, essa decisão foi motivada pela questão do curto prazo para desenvolvimento, e a questão da baixa curva de aprendizagem dessa tecnologia.


### Interface

####O prenchimento dos campos nas telas de cadastro devem ser validados pelo sistema antes do envio definitivo das informações

### Restrições de Prazo
O projeto SiCAD deve ser implementado durante a disciplina de Desenho de Software, por esse motivo, esse projeto tem um prazo definido para entrega no dia 21/11/2016.

### Aspectos Legais
O software desenvolvido possuirá licença GNU GPL 3.0, portanto é enquadrado como software livre. Dentre as principais características destacam-se:
* Liberdade de execução do programa
* Liberdade de estudo do programa e adaptação
* Liberdade da livre distribuição de cópias do programa
* Liberdade de aperfeiçoar o produto, e liberar as melhorias desenvolvidas para a comunidade

### Padrão
* O sistema deve apresentar a arquitetura em camadas, além disso deve utilizar o paradigma orientado a objetos.
* O sistema deve alta coesão nas classes
* O sistema deve possuir baixo acoplamento