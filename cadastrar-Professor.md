### CADASTRAR PROFESSOR

### DESCRIÇÃO
Efetuar o cadastro do professor da disciplina

### ATORES
1. Funcionários da Secretaria.

### PRÉ-CONDIÇÕES
1. Professor responsável pela disciplina
2. Carga horária.
3. Nome da disciplina




### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de disciplinas.
2. Sistema exibe as disciplinas já cadastradas (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR".
4. Sistema exibe a tela de cadastro de responsáveis, com os seguintes campos: PROFESSOR RESPONSÁVEL, NOME DISCIPLINA, CARGA HORÁRIA.
5. O usuário preenche todos os campos e clica em "SALVAR".
6. O sistema valida as informações de acordo com as regras: R1.
7. Sistema exibe mensagem de sucesso "Disciplina salva com sucesso".

### FLUXOS ALTERNATIVOS 
** Nome do responsável duplicado **
  1. Sistema valida regra de negócio R1.


### ESTRUTURAS DE DADOS
**(RESPONSÁVEL)**
1. Professor Responsável.
2. Nome Disciplina.
3. Carga Horária.

### REGRAS DE NEGÓCIO

**(R1)**Validar disciplina
- O sistema não deve permitir cadastrar nome de disciplina já existente, mesmo sendo com professores diferentes responsáveis.