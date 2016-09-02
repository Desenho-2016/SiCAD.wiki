### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
02/09|0.1|Primeira versão do Caso de Uso *Confirmar Alterações*| Pedro Sales |

## UC-04: Confirmar Alterações
>[Descrição](UC-05#descrição)

>[Atores](UC-05#atores)

>[Pré-Condições](UC-05#pré-condições)

>[Fluxos de Evento](UC-05#fluxos-de-eventos)

>>[Fluxo Básico](UC-05#fluxo-básico)

>>[Fluxo Alternativo](UC-05#fluxo-alternativo)

>>[Fluxo de Exceção](UC-05#fluxo-de-exceção)

>[Regras de Negócio](UC-05#regras-de-negócio)

>[Pós-Condições](UC-05#pós-condições)


### Descrição

Este caso de uso representa o processo aprovação de inclusão e edição de disciplinas executada pelo Administrador do Sistema.

### Atores

| Tipo           | Nome               |
|----------------|--------------------|
| Ator Principal | Administrador |

### Pré-Condições

* O Administrados deve estar logado no sistema SiCAD para que possa executar este caso de uso.
* Devem haver edições e/ou inclusões pendentes de aprovação no sistema SiCAD.

### Fluxos de Eventos

#### Fluxo Básico

O Fluxo Básico deste caso de uso se inicia quando o Administrador acessa a página de Pendencias. 

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| P-01 | O Administrador seleciona a aba "Inclusões" | [FA01] | 
| P-02 | O Administrador verifica a lista de Inclusões e seleciona uma Inclusão | |
| P-03 | O Sistema exibe os dados da disciplina inclusa com as opções "Negar" e "Confirmar" | [FE01] [RN10]|
| P-04 | O Administrador analisa a Disciplina inclusa e seleciona "Confirmar" | |
| P-05 | O Administrador é redirecionado para a lista de Inclusões atualizada | |
 

#### Fluxo Alternativo 

> #### **FA01 - Excluir Disciplina**

> Este fluxo alternativo representa o processo de aprovação de uma edição de Disciplina. 

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| P-01 | O Administrador seleciona a aba "Edições" | | 
| P-02 | O Administrador verifica a lista de Edições e seleciona uma Edição | |
| P-03 | O Sistema exibe os dados da disciplina editada com as modificações executadas e opções "Negar" e "Confirmar" | [FE02] [RN10] |
| P-04 | O Administrador analisa a Disciplina inclusa e seleciona "Confirmar" | |
| P-05 | O Administrador é redirecionado para a lista de Edições atualizada | |

#### Fluxo de Exceção

| ID | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|
| FE01 | O Administrador seleciona a opção "Negar" e o Administrador é redirecionado para a lista de Inclusões atualizada |
| FE02 | O Administrador seleciona a opção "Negar" e o Administrador é redirecionado para a lista de Edições atualizada |
### Regras de Negócio

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|--------------------------|
| [RN10] | O Usuário responsável é notificado da conclusão da requisição |

### Pós-Condições

* As modificações e/ou inclusões concluídas ficam disponíveis a todos os usuários do sistema