### GERAR MENSALIDADE

### DESCRIÇÃO

Emitir boleto de mensalidade.

### ATORES
1. Funcionários da Secretaria.
2. Aluno.

### PRÉ-CONDIÇÕES

1. [Aluno cadastrado](Cadastrar-Aluno)

### FLUXO PRINCIPAL
1. Usuário acessa página de emissão de boleto.
2. Sistema exibe boletos pagos e novos a serem gerados.
3. Usuário seleciona a opção de gerar boleto.
4. Sistema exibe a tela o boleto emitido, com os seguintes campos: NOME, TURNO, CURSO, VALOR, CONDIÇÕES DE TAXAS E JUROS (em caso de vencimento do boleto).
5. Sistema preenche automaticamente os campos(com dados do cadastro).
6. Usuário seleciona "IMPRIMIR".
7. Usuário imprime o boleto.
8. Sistema termina exibindo mensagem de sucesso "Mensalidade Gerada".


### FLUXOS ALTERNATIVOS 
**Fluxo alternativo**
1. Usuário seleciona mais alunos do que permite no cadastro da turma.
2. O sistema exibe mensagem "Limite de turma ultrapassado".
3. O sistema não efetua a enturmação.

### ESTRUTURAS DE DADOS
**(GERAR BOLETO)**

1. Nome do aluno.
2. Valor a pagar.
3. Data de vencimento.

### REGRAS DE NEGÓCIO

**(RN1)** GERAR SEGUNDA VIA

- Sistema vai gerar a segunda via do boleto com nova data de vencimento.
- Atualizando valores de juros pelo atraso.

