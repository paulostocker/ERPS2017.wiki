
### DESCRIÇÃO
---
Efetuar o cadastro de alunos no sistema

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
6. Sistema valida as informações de acordo com as regras: [RN1](#regras-de-neg%C3%93cio), [RN2](#regras-de-neg%C3%93cio)
7. Sistema exibe mensagem de sucesso turma salva com sucesso

### FLUXO ALTERNATIVO
(Fluxo alternativo)

(Passo 1)

(Passo 2)

(Passo 3)
### ESTRUTURA DE DADOS
**TURMA**
1. MATRICULA
3. RESPONSAVEL
2. [PESSOA](https://github.com/paulostocker/ERPS2017/wiki/Cadastrar-Pessoa)

### REGRAS DE NEGÓCIO

(**RN1**) Validar o nome da turma:
- O sistema não deve cadastrar turma se já existir uma com o mesmo nome

(**RN2**) Validar a duplicidade de curso/ano/disciplina:
- O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso
