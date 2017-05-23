### CADASTRAR ALUNO

### DESCRIÇÃO
Efetuar o cadastro do aluno.

### ATORES
1. Funcionários da Secretaria.

### PRÉ-CONDIÇÕES
1. Responsável (se menor de 18 anos)



### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de alunos.
2. Sistema exibe alunos já cadastrados (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR".
4. Sistema exibe a tela de cadastro de alunos, com os seguintes campos: NOME, CPF, RG, ENDEREÇO, RESPONSÁVEL, DATANASCIMENTO, SEXO.
5. O usuário preenche todos os campos e clica em "SALVAR".
6. O sistema valida as informações de acordo com as regras: R1.
7. Sistema exibe mensagem de sucesso "Aluno salvo com sucesso".

### FLUXOS ALTERNATIVOS 

1. Sistema valida regra de negócio R1.
2 . Sistema valida regra de negócio R2.

### ESTRUTURAS DE DADOS
**(RESPONSÁVEL)**
1. Nome
2. CPF
3. RG
4. Endereço
5. Responsável
6. DATANASCIMENTO
7. SEXO

### REGRAS DE NEGÓCIO

**(R1)**Validar CPF/RG
 - Sistema deve verificar CPF/RG, se existente.
**(R2)**Verificar Idade
 - Sistema deve verificar se aluno tem idade maior de 18, se não, deve possuir um responsável.
