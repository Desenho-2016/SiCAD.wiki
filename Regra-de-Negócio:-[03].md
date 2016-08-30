## RN03: Campos no qual apenas o administrador pode criar, ler, atualizar e excluir
### Criação de disciplinas

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Alterável |
|-------|---------|------------|----------------|--------------|
| Nome da disciplina | texto | Números e Caracteres Especiais | 50 Caracteres | sim |
| Professor da disciplina | texto | Números e Caracteres Especiais | 50 Caracteres | sim |
| Quantidade de créditos | inteiro | apenas números | - | Sim |
| Horários | data: AAAA:MM:DD:HH:MM  | apenas números | - | Sim |


### Sumário de Regras de Negócio

> 01: [Campos que podem ser alterados pelo usuário](Regra-de-Negócio%3A-%5B01%5D)

> 02: [Campos a serem preenchidos pelo usuário durante o cadastro](Regra-de-Negócio%3A-%5B02%5D)

> 03: Campos no qual apenas o administrador pode criar, ler, atualizar e excluir

> 04: [Desativar conta](Regra-de-Negócio%3A-%5B04%5D)

> 05: [Campos a serem preenchidos pelo usuário ao informar seus dados na disciplina](Regra-de-Negócio%3A-%5B05%5D)

> 06: [Caractere especial para exibição](Regra-de-Negócio%3A-%5B06%5D)