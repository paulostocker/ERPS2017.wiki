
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
6. Sistema valida as informações de acordo com as regras: [RN1](#regras-de-neg%C3%93cio), [RN2](#regras-de-neg%C3%93cio)
7. Sistema exibe mensagem de sucesso: pessoa salva com sucesso

### FLUXO ALTERNATIVO
(Fluxo alternativo)

(Passo 1)

(Passo 2)

(Passo 3)
### ESTRUTURA DE DADOS
**PESSOA**
1. NOME
2. SEXO
3. DTNASCIMENTO
4. CPF
5. RG

### REGRAS DE NEGÓCIO

(**RN1**) Validar o CPF/RG:
- O sistema não deve cadastrar pessoa se já existir uma com o mesmo CPF e/ou RG

(**RN2**) Validar a duplicidade de curso/ano/disciplina:
- O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso

