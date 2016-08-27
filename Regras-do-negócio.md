|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|26/08/2016|0.1|Documento das regras de negócio|Ruan N. Herculano Pereira|
----


###1. Introdução

As regras de negócio aqui apresentadas, expressam a necessidade na aplicação, modelando o comportamento do software em função das requisições do usuário. Este Documento tem como objetivo especificar as regras de negócio do sistema SiCAD, a fim de fornecer uma base para o desenvolvimento do mesmo. 

###2. Regras de Negócio

####2.1. Logar no sistema

#####2.1.1. Acesso ao sistema

Descrição: Para o usuário ter acesso ao sistema, bem como ter acesso a todas as suas funcionalidades, é necessário logar (entrar com usuário e senha cadastrados).

#####2.1.2. Restrições de funcionalidades

Descrição: Apenas o administrador do sistema terá permissões de visualizar os dados dos usuários do sistema em sua especificidade. Todos os dados fornecidos ao sistema são para demonstração de dados num domínio geral.

#####2.1.3. Desconexão programada

Descrição: Após o 10 minutos logado e sem atividade no sistema, o usuário será automaticamente deslogado.

####2.2. disciplinas

#####2.2.1. Validação das disciplinas

Descrição: Os usuários não poderão cadastrar disciplinas, apenas vão poder vincular seus dados a mesma.

#####2.2.2. Validação da quantidade de vezes que cursou a disciplina

Descrição: O usuário vai ser obrigado a informar a quantidade de vezes que cursou a disciplina.

#####2.2.3. Validação do nível de conhecimento da disciplina.

Descrição: O usuário é obrigado a informar seu nível de conhecimento dos conteúdos ministrados na disciplina.

#####2.2.4. Validação da carga horária empregada a disciplina

Descrição: Os usuários não poderão informar uma carga horária maior de que 80 horas semanais para uma disciplina ou um valor negativo.

#####2.2.5. Validação das notas apresentadas ao sistema

Descrição: O sistema só aceitará as menções (sr, ii, mi, mm, ms, ss)(posso especificar isso mais a frente).

#####2.2.6. Termos de uso.

Descrição: Ao logar no sistema pela primeira vez, o usuário vai ter que aceitar os termos de uso, caso contrário será redirecionado a tela de login. Ao concordar com os termos de licença, o usuário concorda em fornecer dados fidedignos ao sistema, bem como, não responsabiliza os produtores do sistema por quaisquer tipos de informações fornecidas que possam lesar seus utilizadores.    

####2.3. Manter Usuário

#####2.3.1. Cadastro do usuário

Descrição: Para cadastrar-se como usuário, o mesmo deve fornecer dados como: nome de usuário, email e senha (mais algum outro dado importante?)

#####2.3.2. Os nomes não passam de 50 caracteres

Descrição: O usuário poderá cadastrar e editar nomes com até 50 caracteres.

#####2.3.3. O cadastramento da senha

Descrição: A senha poderá ter de 8 a 16 dígitos, alfanuméricos obrigatórios em qualquer registro.

#####2.3.4. O cadastramento do email

Descrição: para cadastrar um email válido, o usuário irá ter que informar um `@` no conjunto de caracteres informados. (podemos validar esse email também de outra forma)

#####2.3.5. Restrição do cadastro do usuário

Descrição: Não haverá nenhuma espécie de restrição para se cadastrar no sistema, dês de que o mesmo cumpra com os parâmetros cadastrais citados na seção '2.3.1. Cadastro do usuário' <= (vou linkar essa seção após os feed backs de vcs.)

#####2.3.6. Restrição da alteração do usuário

Descrição: O usuário poderá alterar seus dados cadastrais, dês que que cumpra os parâmetros de cadastramento.

#####2.3.7. Restrição da exclusão do usuário

Descrição: O usuário não poderá ser excluído do sistema (podemos mudar depois e analisar o impacto disso na implementação para não crescer o escopo).