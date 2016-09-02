### Histórico de Revisão
Data | Versão | Descrição | Autor |
:---:|:------:|:---------:|:-----:|
02/09|0.1|Primeira versão do Caso de Uso *Confirmar Alterações*| Pedro Sales |

## UC-08: Avaliar Comentários
>[Descrição](UC-08#descrição)

>[Atores](UC-08#atores)

>[Pré-Condições](UC-08#pré-condições)

>[Fluxos de Evento](UC-08#fluxos-de-eventos)

>>[Fluxo Básico](UC-08#fluxo-básico)

>>[Fluxo Alternativo](UC-08#fluxo-alternativo)

>>[Fluxo de Exceção](UC-08#fluxo-de-exceção)

>[Regras de Negócio](UC-08#regras-de-negócio)

>[Pós-Condições](UC-08#pós-condições)


### Descrição

Este caso de uso representa o processo avaliação e aprovação de comentários de usuários executado pelo Administrador.

### Atores

| Tipo           | Nome               |
|----------------|--------------------|
| Ator Principal | Administrador |

### Pré-Condições

* O Administrados deve estar logado no sistema SiCAD para que possa executar este caso de uso.
* Devem haver comentários postados nas disciplinas em questão.

### Fluxos de Eventos

#### Fluxo Básico

O Fluxo Básico deste caso de uso se inicia quando o Administrador acessa a página de uma Disciplina. 

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| P-01 | O Administrador analisa os comentários da disciplina |  | 
| P-02 | O Administrador conclui que o comentário é pertinente |[FA01] |

#### Fluxo Alternativo 

> #### **FA01 - Excluir Comentário**

> Este fluxo alternativo representa o processo de exclusão de um comentário. 

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| P-01 | O Administrador conclui que o comentário postado não é pertinente ou é ofensivo | | 
| P-02 | O Administrador seleciona a opção "Excluir Comentário" | |
| P-03 | O Sistema exibe a mensagem: "Deseja realmente excluir o comentário?" com as opções "Sim" e "Não" | |
| P-04 | O Administrador seleciona a opção "Sim" | [FE01] |
| P-05 | A lista de comentários é atualizada | |

#### Fluxo de Exceção

| ID | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|
| FE01 | O Administrador seleciona a opção "Não" e retorna para a página da disciplina |

### Regras de Negócio

Não se aplica

### Pós-Condições

* O comentário excluído não é mais exibido na disciplina 