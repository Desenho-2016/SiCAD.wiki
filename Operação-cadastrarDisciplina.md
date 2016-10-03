### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
31/08|0.3|Versão Inicial| Ruan Nawe |
01/09|0.4|Evolução do contrato de operação| Pedro Sales|
01/09|1.0|Atualização das Pré- Condições e Pós-Condições| Pedro Sales|
03/09|1.1|Atualização das Pré- Condições | Ruan N. Herculano Pereira|

### Dados da Operação

* **Nome**: cadastrarDisciplina. 
* **Parâmetros**: nomeDisciplina: string, avaliações: [], posicaoFluxo: integer, professor: string, pesoAvaliacoes[float], notasUsuario: [float], semestreUsuario: Semestre, usuario: Usuario

### Referências Cruzadas

1. Caso de Uso 03: [Manter Disciplina](https://github.com/Desenho-2016/SiCAD/wiki/UC-03#cadastrar-disciplina)

### Pré-Condições

* Um usuário preveamente cadastrado já acessou o sistema e acessou a página de cadastro de disciplina.
* Um usuário preveamente cadastrado precisa ter permissão de administrador para poder cadastrar uma disciplina.

### Pós-Condições

* Foi criada uma instância _disciplina_ de Disciplina (criação da instância)
* _disciplina foi populada com os dados inerentes à Disciplina.
* _disciplina.nomeDisciplina_ tornou-se o identificador da disciplina no sistema.
* _disciplina.professor_ tornou-se o professor lecionante da disciplina. 
* _disciplina.posicaoFluxo_ tornou-se a posicao da disciplina no fluxo do curso.
* _disciplina.avaliacoes_ tornou-se as avaliações apicadas na disciplina no decorrer do semestre, bem como o peso de cada uma.
* As notas (notasUsuario), bem como o _usuário_ e o _semestreUsuario_, foram associadas à _disciplina_.
* As notas associadas estão disponíveis para futuras operações
 