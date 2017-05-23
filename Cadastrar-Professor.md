
### DESCRIÇÃO
---
Efetuar o cadastro de professores no sistema

### ATORES
---
1. Secretária

### PRÉ-CONDIÇÕES
---
- Cadastro de Pessoa

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de professores
2. Sistema exibe professores já cadastradas
3. Usuário seleciona a opção incluir
4. Sistema abre a tela de inclusão com os campos: PESSOA, TITULO
5. Usuário preenche todos os campos e clica em salvar
6. Sistema valida as informações de acordo com as regras: [RN1](#regras-de-neg%C3%93cio)
7. Sistema exibe mensagem de sucesso turma salva com sucesso

### FLUXO ALTERNATIVO

- Registro da pessoa duplicada
- Sistema valida regra de negócio RN1
- Sistema exibe mensagem "Já existe um professor vinculado a essa pessoa"

### ESTRUTURA DE DADOS
**PROFESSOR**
1. TITULO
2. [PESSOA](https://github.com/paulostocker/ERPS2017/wiki/Cadastrar-Pessoa)

### REGRAS DE NEGÓCIO

(**RN1**) Validar pessoa:
- O sistema não deve cadastrar professor se já existir um usando essa pessoa
