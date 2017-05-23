### CADASTRAR PROFESSOR

### DESCRIÇÃO
Efetuar o cadastro do professor do professor

### ATORES
1. Funcionários da Secretaria.

### PRÉ-CONDIÇÕES
1. Responsável por uma disciplina


### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de professor.
2. Sistema exibe lista de professores já cadastradas (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR".
4. Sistema exibe a tela de cadastro de professores, com os seguintes campos: NOME, CPF, RG, ENDEREÇO, DISCIPLINA RESPONSÁVEL.
5. O usuário preenche todos os campos e clica em "SALVAR".
6. O sistema valida as informações de acordo com as regras: R1, R2.
7. Sistema exibe mensagem de sucesso "Professor salva com sucesso".

### FLUXOS ALTERNATIVOS 
** Nome do responsável duplicado **
  1. Sistema valida regra de negócio R1.
  2. Sistema valida regra de negócio R2.


### ESTRUTURAS DE DADOS
**(RESPONSÁVEL)**
1. Nome
2. CPF
3. RG
4. Endereço
5. Disciplina Responsável

### REGRAS DE NEGÓCIO

**(R1)**Validar Responsabilidade por disciplina
 - Sistema deve verificar se o professor possui disciplina por qual é responsável.

**(R2)**Validar CPF/RG
 - Sistema verifica duplicidade