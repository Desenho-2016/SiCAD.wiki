### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
31/08|0.3|Versão Inicial| Ruan Nawe |
01/09|0.4|Evolução do contrato de operação| Pedro Sales|
01/09|1.0|Atualização das Pré- Condições e Pós-Condições| Pedro Sales|

### Dados da Operação

* **Nome**: cadastrarNotas()
* **Parâmetros**: ( disciplina: Disciplina, semestre: Semestre, notas: float, usuario:Usuario )

### Referências Cruzadas

1. Caso de Uso 05: [Cadastrar notas](https://github.com/Desenho-2016/SiCAD/wiki/UC-05)

### Pré-Condições

* Um usuário preveamente cadastrado já acessou o sistema e acessou a página de visualização de uma disciplina e clicou na opção "Cadastrar Nota".

### Pós-Condições

* Foi criada uma instância _notasCadastrais_ de Nota
* _notasCadastrais.usuario_ tornou-se o representante das notas cadastradas na disciplina
* _notasCadastrais.notas tornou-se o registro das notas nas avaliações do usuário na disciplina
* _notasCadastrais.semestre tornou-se a referência do semestre em que o usuário cursou aquela matéria
* _notasCadastrais_ é vinculada a _disciplina_
* As _notasCadastrais_ estão disponíveis para as operações do sistema