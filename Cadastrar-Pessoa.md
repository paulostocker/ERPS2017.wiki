
### DESCRIÇÃO
---
Efetuar o cadastro de pessoas no sistema

### ATORES
---
1. Secretária

### PRÉ-CONDIÇÕES
---
- NONTIENE

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de pessoas
2. Sistema exibe pessoas já cadastradas
3. Usuário seleciona a opção incluir
4. Sistema abre a tela de inclusão com os campos: NOME, SEXO, DTNASCIMENTO, CPF, RG
5. Usuário preenche todos os campos e clica em salvar
6. Sistema valida as informações de acordo com as regras: [RN1](#regras-de-neg%C3%93cio)
7. Sistema exibe mensagem de sucesso: pessoa salva com sucesso

### FLUXO ALTERNATIVO
- CPF/RG duplicado
- Sistema valida regra de negócio [RN1](#regras-de-neg%C3%93cio)
- Sistema exibe mensagem "Já existe uma pessoa com o mesmo CPF/RG cadastrada"

### ESTRUTURA DE DADOS
**PESSOA**
- NOME
- SEXO
- DTNASCIMENTO
- CPF
- RG

### REGRAS DE NEGÓCIO

(**RN1**) Validar o CPF/RG:
- O sistema não deve cadastrar pessoa se já existir uma com o mesmo CPF e/ou RG

