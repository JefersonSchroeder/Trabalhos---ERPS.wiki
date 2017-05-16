### CADASTRAR RESPONSÁVEL

### DESCRIÇÃO
Efetuar o cadastro dos responsáveis pelo aluno

### ATORES
1. Funcionários da Secretaria

### PRÉ-CONDIÇÕES
1. Ser maior de 18 anos.



### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de responsáveis.
2. Sistema exibe os responsáveis já cadastrados (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR"
4. Sistema exibe a tela de cadastro de responsáveis, com os seguintes campos: NOME, CPF, RG, IDADE, NOME DO ALUNO.
5. O usuário preenche todos os campos e clica em "SALVAR"
6. O sistema valida as informações de acordo com as regras: R1
7. Sistema exibe mensagem de sucesso "Responsável salvo com sucesso" 

### FLUXOS ALTERNATIVOS 
** Nome do responsável duplicado **
  1. Sistema valida regra de negócio R1.


### ESTRUTURAS DE DADOS
**(RESPONSÁVEL)**
1. Nome
2. Idade
3. CPF
4. RG
5. Nome do aluno

### REGRAS DE NEGÓCIO

**(R1)**Validar o nome do responsável
- O sistema deve liberar o cadastro do responsável com um nome já existente, pois ele pode ser responsável por mais de um aluno.