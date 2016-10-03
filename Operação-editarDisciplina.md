### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
31/08|0.3|Versão Inicial| Ruan Nawe |
01/09|0.4|Evolução do contrato de operação| Pedro Sales|
01/09|1.0|Atualização das Pré- Condições e Pós-Condições| Pedro Sales|
03/09|1.1|Atualização das Pré- Condições | Ruan N. Herculano Pereira|

### Dados da Operação

* **Nome**: editarDisciplina. 
* **Parâmetros**: idDisciplina: idDisciplina, disciplina: Disciplina, nomeDisciplina: string, avaliações: [], posicaoFluxo: integer, professor: string, pesoAvaliacoes[float], Usuario:usuario;
### Referências Cruzadas

1. Caso de Uso 03: [Manter Disciplina](https://github.com/Desenho-2016/SiCAD/wiki/UC-03#fa03---editar-disciplina)

### Pré-Condições

* Um usuário preveamente cadastrado já acessou o sistema e acessou a página de visualização de uma disciplina e selecionou a opção "Editar"

* Um usuário preveamente cadastrado precisa ter permissão de administrador para poder editar uma disciplina.

### Pós-Condições

* O sistema trouxe as informações cadastradas da disciplina por meio do _idDisciplina_  
* disciplina.nomeDisciplina tornou-se o novo identificador da disciplina no sistema.
* disciplina.professor tornou-se o novo professor lecionante da disciplina.
* disciplina.posicaoFluxo tornou-se a nova posicao da disciplina no fluxo do curso.
* disciplina.avaliacoes tornou-se as novas avaliações apicadas na disciplina no decorrer do semestre, bem como os novos peso de cada uma. 
* O usuário Administrador autoriza a modificação da disciplina
* Os dados cadastrados tornam-se disponíveis para todos os usuários.