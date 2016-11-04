[1. _Singleton_](#1-singleton)

[2. _Strategy_](#2-strategy)

[3. Referências](#3-referências)

----
## 1. _Singleton_

"O padrão Singleton permite criar objetos únicos para os quais há apenas uma instância."

Nesta aplicação, o objeto _Session_ é instanciado uma vez, e acessado sempre que um usuário tenta se logar. Ocorre uma verificação, na qual o usuário é armazenado dentro da instância de _Session_, caso tenha informado os dados corretos.Neste caso, ele é logado com sucesso na aplicação.

No logout, a mesma instância de _Session_ é novamente chamada, e a sessão do usuário lá armazenado é destruída. Além disso, a instância é chamada em algumas páginas e controladoras, para verificar se há um usuário logado ou se ele tem permissão para acessar determinado conteúdo.

### 1.1 Diagrama de Classes

![](https://raw.githubusercontent.com/wiki/Desenho-2016/SiCAD/img/singleton.png)

### 1.2 Código Implementado

![](https://raw.githubusercontent.com/wiki/Desenho-2016/SiCAD/img/sessionshelper.png)
![](https://raw.githubusercontent.com/wiki/Desenho-2016/SiCAD/img/sessionscontroller.png)
![](https://raw.githubusercontent.com/wiki/Desenho-2016/SiCAD/img/applicationcontroller.png)


## 2. _Strategy_

### 2.1 Diagrama de Classes
Na Universidade de brasília cada professor pode escolher a forma pela qual irá calcular a menção de sua disciplina. Desta forma o cálculo da menção pode variar em diversos aspectos, como por exemplo, a menção pode ser calculada utilizando raiz quadrada, média simples. média ponderada, e outros tipos. O código em si poderia ser efetuado na classe Menção, de modo que o método de cálculo seria composto por várias estruturas condicionais. Dessa forma o código ficaria longo e complicado de se entender, além disso, com o acréscimo de novas disciplinas a manutenibilidade desse sistema ficaria bem cara, uma vez que essa solução não iria escalar para um número grande de disciplinas.


A solução para esse problema é a aplicação da herança, ela pode ser aplicada para dividir a lógica. Neste caso cria-se uma superclasse em que o cálculo do valor da menção seria representado por um método abstrato, o qual seria implementado pelas subclasses com cada variação. A implementação ficaria da seguinte forma:

![](http://imageshack.com/a/img921/7417/JKfvYp.png)

Um dos problemas dessa solução é a explosão de subclasses que vai acontecer, devido às várias possibilidades de implementação. Para uma solução otimizada é necessário manter a mesma instância de Menção sem duplicar o código. Ao analisar melhor, conclui-se que a herança não é a melhor abordagem para resolver esse problema, é necessário uma solução que permita que diferentes algoritmos de cálculo de menção possam ser utilizados pela classe Menção. Adicionalmente, é desejável que não haja duplicação de código e que o mesmo algoritmo de cálculo possa ser utilizado por diferentes disciplinas. 

A solução que se encaixa nos requisitos é aplicar o padrão Strategy, de modo que, a classe Menção delegue a lógica de cálculo para a instância de uma classe que a compõe. Dessa forma, para trocar o comportamento do cálculo do valor do estacionamento, basta trocar a classe que está o componto. Essa classe também poderia ser parametrizada e ser reutilizada no contexto de diversas disciplinas.

![](http://imageshack.com/a/img923/1217/XDhl4G.png)


### 2.2 Código Implementado

#### Classe principal composta pela interface
![](http://imageshack.com/a/img924/1522/rchddG.jpg)

Classe Mention delegando para uma classe que a compõe o cálculo


#### Interface a partir de Módulos como mixins

![](http://imageshack.com/a/img924/5321/DLCFT1.jpg)

A interface MentionCalculate abstrai o algoritmo de cálculou

#### Classes Concretas

Classes que implementam o método calcular declarado na interface

![](http://imageshack.com/a/img923/3580/OGdAcC.jpg)

![](http://imageshack.com/a/img922/5751/LjjQVM.jpg)

## 3. Referências

[http://www.devmedia.com.br/padrao-de-projeto-singleton-em-java/26392](http://www.devmedia.com.br/padrao-de-projeto-singleton-em-java/26392)

