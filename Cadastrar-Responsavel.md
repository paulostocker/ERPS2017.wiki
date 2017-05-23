
### DESCRIÇÃO
---
Efetuar o cadastro de responsavel no sistema

### ATORES
---
1. Secretária

### PRÉ-CONDIÇÕES
---
- Cadastro de Pessoa

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de responsaveis
2. Sistema exibe responsaveis já cadastradas
3. Usuário seleciona a opção incluir
4. Sistema abre a tela de inclusão com os campos: PESSOA
5. Usuário preenche todos os campos e clica em salvar
6. Sistema valida as informações de acordo com as regras: [RN1](#regras-de-neg%C3%93cio)
7. Sistema exibe mensagem de sucesso responsavel salvo com sucesso

### FLUXO ALTERNATIVO

- Registro da pessoa/nome responsavel duplicada
- Sistema valida regra de negócio RN1, RN2
- RN1: Sistema exibe mensagem "Já existe um responsavel com esse nome"
- RN2: Sistema exibe mensagem "Já existe um responsavel vinculado a essa pessoa"

### ESTRUTURA DE DADOS
**RESPONSAVEL**
1. [PESSOA](https://github.com/paulostocker/ERPS2017/wiki/Cadastrar-Pessoa)

### REGRAS DE NEGÓCIO

(**RN1**) Validar a responsavel:
- O sistema não deve cadastrar responsavel se já existir uma com o mesmo nome

(**RN1**) Validar pessoa:
- O sistema não deve cadastrar responsavel se já existir um usando essa pessoa