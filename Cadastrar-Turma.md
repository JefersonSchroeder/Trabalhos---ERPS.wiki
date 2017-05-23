### CADASTRAR TURMA

### DESCRIÇÃO
Efetuar o cadastro de turmas no sistema.

### ATORES
1. Funcionário da Secretaria

### PRÉ-CONDIÇÕES
1. Cadastro de Alunos
2. Cadastro de Disciplina



### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de turmas
2. Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro)
3. Usuário seleciona a opção "INCLUIR"
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA.
5. O usuário preenche todos os campos e clica em "SALVAR"
6. O sistema valida as informações de acordo com as regras: RN1
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso" 

### FLUXOS ALTERNATIVOS 
** Fluxo Alternativo **
1. Sistema valida regra de negócio RN1.


### ESTRUTURAS DE DADOS
**(TURMA)**
1. Nome
2. Curso
3. Disciplina
4. Ano Letivo
5. Curso

### REGRAS DE NEGÓCIO

(RN1) (Regra de Negócio)
 - Sistema verifica se já possuem turmas cadastradas com nome descrito.