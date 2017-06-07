### REQUERER MUDANÇA DE TURMA

### DESCRIÇÃO
Efetuar pedido de transferência do aluno para uma outra turma.

### ATORES
1. Funcionários da Secretaria.
2. Aluno.

### PRÉ-CONDIÇÕES
1. [Aluno cadastrado](Cadastrar-Aluno)
2. [Turma cadastrada](Cadastrar-Turma)


### FLUXO PRINCIPAL
1. Aluno dirige-se até a secretaria e pede mudança de turma.
2. Funcionário da secretaria acessa a tela de enturmação.
3. Sistema mostra a seleção de turmas(apenas do ano letivo atual).
4. Usuário seleciona turma desejada.
5. Sistema vai exibir alunos já enturmados naquela turma(se houver).
6. Usuário seleciona consulta de alunos.
7. Sistema exibe tela de alunos daquele curso.
8. Usuário seleciona aluno(s) a serem enturmados e clica no botão enturmar.
9. Sistema fecha tela de consulta de alunos.
10. Sistema vai atualizar a tela de enturmação.
11. Sistema atualiza o total de alunos matriculados.


### FLUXOS ALTERNATIVOS 
**Fluxo alternativo**
1. Usuário seleciona mais alunos do que permite no cadastro da turma.
2. O sistema exibe mensagem "Limite de turma ultrapassado".
3. O sistema não efetua a enturmação.

### ESTRUTURAS DE DADOS
**(ALTERAÇÃO DE ALUNO NA ENTURMAÇÃO)**
1. Turma.
2. Aluno.
3. Data.
4. Funcionário.

### REGRAS DE NEGÓCIO

**(RN1)** Validar limite de alunos por turma

- Sistema deve consultar o limite de alunos por turma
- Se o limite for ultrapassado, não permitir enturmação

**(RN2)** Validar dependências da biblioteca

- Sistema não deve permitir enturmação de alunos que possuem débitos na biblioteca

**(RN3)** Validar dependência financeira

- Sistema não deve permitir enturmação de alunos que possuem débitos financeiros