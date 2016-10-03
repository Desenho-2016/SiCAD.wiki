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