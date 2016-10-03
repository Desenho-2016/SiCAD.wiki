### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
31/08|0.3|Versão Inicial| Ruan Nawe |
01/09|0.4|Evolução do contrato de operação| Pedro Sales |
01/09|1.0|Atualização das Pré- Condições e Pós-Condições| Pedro Sales |
03/09|1.1|Atualização das Pré- Condições | Ruan N. Herculano Pereira|

### Dados da Operação

* **Nome**: excluirDisciplina 
* **Parâmetros**: idDisciplina: idDisciplina

### Referências Cruzadas

1. Caso de Uso 03: [Manter Disciplinas](https://github.com/Desenho-2016/SiCAD/wiki/UC-03#fa01---excluir-disciplina)

### Pré-Condições

* Um administrador preveamente cadastrado já acessou o sistema e acessou a página de listagem das disciplinas e clicou na opão "excluir disciplina".

* Um usuário preveamente cadastrado precisa ter permissão de administrador para poder excluir uma disciplina.

### Pós-Condições

* O sistema busca _disciplina_ por meio do idDisciplina
* _disciplina_ é desvinculada da lista geral de disciplinas do Sistema
* _disciplina_ não é mais acessível pelos usuários na lista geral de disciplinas