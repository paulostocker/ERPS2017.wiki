
### DESCRIÇÃO
---
Efetuar o cadastro de disciplinas no sistema

### ATORES
---
1. Secretária

### PRÉ-CONDIÇÕES
---
- Cadastro de curso ?

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de disciplinas
2. Sistema exibe disciplinas já cadastradas
3. Usuário seleciona a opção incluir
4. Sistema abre a tela de inclusão com os campos: NOME, SIGLA, CARGAHORARIA, ABREVIACAO 
5. Usuário preenche todos os campos e clica em salvar
6. Sistema valida as informações de acordo com as regras: [RN1](#regras-de-neg%C3%93cio)
7. Sistema exibe mensagem de sucesso disciplina salva com sucesso

### FLUXO ALTERNATIVO
- Nome da disciplina duplicado
- Sistema valida regra de negócio RN1
- Sistema exibe mensagem "Já existe uma disciplina com o mesmo nome"

### ESTRUTURA DE DADOS
**DISCIPLINA**
1. NOME
2. SIGLA
3. CARGAHORARIA
4. ABREVIACAO 

### REGRAS DE NEGÓCIO

(**RN1**) Validar o nome da disciplina/sigla/abreviacao:
- O sistema não deve cadastrar disciplina se já existir uma com 1 ou mais parâmetros iguais
