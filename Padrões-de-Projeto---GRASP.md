 _**"A ferramenta crucial de projeto para desenvolvimento de software é uma mente bem educada em princípios de projeto."**_
Larman Craig.

Com base no estudo do contexto e análise do projeto de objetos, iniciou-se o processo de implementação orientado as boas práticas de projeto e desenvolvimento. Nesse contexto, buscou-se desenvolver os principais casos de uso previstos para a 1ª e 2ª Iteração. Na 3ª Iteração, buscou-se alinhar o desenvolvimento de novas funcionalidades com a aplicação de padrões de projeto, bem como, a análise do trabalho que já havia sido feito a partir desta perspectiva.


## Creator. 

Durante a implementação do caso de uso [Comentar Disciplina](https://github.com/Desenho-2016/SiCAD/wiki/UC-07),notou-se que para o ator **Usuário** criar um objeto Comentário, a criação se daria a partir de uma Disciplina, pois temos uma relação de composição, formada entre Disciplina e Comentário, de modo que, Disciplina contém comentário, e a exclusão de Disciplina implica obrigatoriamente na exclusão de comentário.

Nesse relacionamento, Comentário será sempre parte de Disciplina, e Disciplina gerenciará sua criação e destruição; assim,  Comentário estará em associação de agregação composta com Disciplina.

A decisão de projeto adotada pode ser melhore representada pela visualização dos diagramas parciais de sequencia e de classe.
 
![](https://github.com/Desenho-2016/SiCAD/wiki/img/Sequencia_Criador.png)

Figura 1._Aplicação do padrão Creator em um modelo dinamico_

![](https://github.com/Desenho-2016/SiCAD/wiki/img/Class_Diagram.png)

Figura 2._Aplicação do padrão Creator em um modelo estático_


## Especialista na Informação

Seguindo pelo mesmo contexto abordado acima, supondo que objetos precisam ser capazes de referenciar um Comentário em particular, a partir de uma chave (idComentário, por exemplo), deve existir um objeto que conheça Comentário, e que contenha as informações pertinentes a ele. O objeto que cumpre com os requisitos estabelecidos e conhece Comentário é novamente Disciplina, pois Disciplina conhece todos os Comentários que possuí, deste modo pode assumir essa responsabilidade.

## Controller.
De acordo com o princípio de Separação Modelo-Visão, sabe-se que objetos da camada View não devem conter lógica de aplicação ou "negócio". Assim, quando objetos da camada View nessecitam de realizar tarefas que envolvem lógica de aplicação, necessita-se delegar (enviar a tarefa para outro objeto) a solicitação para objetos do domínio, da camada de domínio.

O padrão Controller é utilizado para conectar a camada View e a camada de domínio (Model), seguindo o padrão MVC já previamente estabelecido no [Documento de Arquitetura](https://github.com/DesenhoDeSofwareUNB/SisGP/wiki/Documento-de-Arquitetura). 
Para cada Model, utilizou-se uma Controller, e cada Controller é responsável por receber todas as requisições do usuário. Seus métodos, chamados actions, são responsáveis pela página, controlando qual model usar e qual view mostrar ao usuário.

O padrão Controller pode ser melhor compreendido apartir do Diagrama de Sequência abaixo:

![](https://github.com/Desenho-2016/SiCAD/wiki/img/Diagrama de Sequencia MVC - RubyonRails.png)

1 - O navegador faz uma solicitação HTTP GET para a url "/ users". Então busca-se em meio as rotas a rota específica.

2 - A requisição GET encontra na rota "/users" possui "users#index". Neste momento busca-se na Controller de Usuário, users_controller e executar a action index.

3 - A variável de escopo @user recebe User.all, recebendo todos os objetos da classe User, no entanto, a Controller não sabe o que é user. Então a Controller olha para a Model User e a distingue.

4 - A Model, em seguida, confirma a Controller sobre a existencia de User.

5 - Agora que a Controller pode compreender @users = User.all. Como a action index é um padrão no Rails, ele cria automaticamente o template "index.html.erb".

6 - Finalmente, a View ("index.html.erb") envia a Model como uma resposta HTML para o navegador.




