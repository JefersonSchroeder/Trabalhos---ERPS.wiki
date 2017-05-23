### CADASTRAR ENTURMAÇÃO

### DESCRIÇÃO
Efetuar o cadastro da enturmação.

### ATORES
1. Funcionários da Secretaria.

### PRÉ-CONDIÇÕES
1. Cadastro Alunos
2. Cadastro Disciplina



### FLUXO PRINCIPAL
1. Usuário acessa o cadastro da enturmação.
2. Sistema exibe as enturmações já cadastradas (exibir todos os campos do cadastro).
3. Usuário seleciona a opção "INCLUIR".
4. Sistema exibe a tela de cadastro da enturmação, com os seguintes campos: PROFESSOR, ALUNOS, NUMERO DE ALUNOS NA TURMA, DISCIPLINAS.
5. O usuário preenche todos os campos e clica em "SALVAR".
6. O sistema valida as informações de acordo com as regras: R1.
7. Sistema exibe mensagem de sucesso "Enturmação salva com sucesso".

### FLUXOS ALTERNATIVOS 

1. Sistema valida regra de negócio R1.


### ESTRUTURAS DE DADOS
**(RESPONSÁVEL)**
1. Professor.
2. Disciplina.
3. Alunos.
4. Número de alunos na turma.

### REGRAS DE NEGÓCIO

**(R1)**Validar Enturmação
- O sistema deve verificar o número de alunos por enturmação. Manter um padrão de valor em cada.