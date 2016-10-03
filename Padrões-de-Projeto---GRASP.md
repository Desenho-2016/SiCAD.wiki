 _**"A ferramenta crucial de projeto para desenvolvimento de software é uma mente bem educada em princípios de projeto."**_
Larman Craig.

Com base no estudo do contexto e análise do projeto de objetos, iniciou-se o processo de implementação orientado as boas práticas de projeto e desenvolvimento. Nesse contexto, buscou-se desenvolver os principais casos de uso previstos para a 1ª e 2ª Iteração. Na 3ª Iteração, buscou-se alinhar o desenvolvimento de novas funcionalidades com a aplicação de padrões de projeto, bem como, a análise do trabalho que já havia sido feito a partir desta perspectiva.


O padrão implementado foi o padrão Creator. 
Durante a implementação do caso de uso [Manter Disciplina](https://github.com/Desenho-2016/SiCAD/wiki/UC-03) notou-se que para o ator **Administrador** criar um objeto Disciplina, este ator deve também obrigatoriamente criar o objeto Professor, de modo que Disciplina contém Professor. 
Outro caso identificado foi no caso de uso [Comentar Disciplina](https://github.com/Desenho-2016/SiCAD/wiki/UC-07), onde temos uma relação de composição, formada entre Disciplina e comentário, de modo que, Disciplina contém comentário, e a exclusão de Disciplina implica obrigatoriamente na exclusão de comentário.

Nessas duas relações, Professor e Comentário serão sempre parte de Disciplina, e Disciplina gerenciará sua criação e destruição; assim, Professor e Comentário estarão estarão em associação de agregação composta com Disciplina.

A decisão de projeto adotada pode ser melhore representada pela visualização dos diagramas parciais de sequencia e de classe.
  


[https://github.com/Desenho-2016/SiCAD/wiki/Documento-de-caso-de-Uso](Documento de Casos de Uso)