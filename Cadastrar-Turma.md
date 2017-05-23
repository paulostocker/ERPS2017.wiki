
### DESCRIÇÃO
---
Efetuar o cadastro de turmas no sistema

### ATORES
---
1. Secretária

### PRÉ-CONDIÇÕES
---
- Cadastro de curso
- Cadastro de disciplina

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de turmas
2. Sistema exibe turmas já cadastradas
3. Usuário seleciona a opção incluir
4. Sistema abre a tela de inclusão com os campos: NOME, TURNO, CURSO, DISCIPLINA, ANO LETIVO
5. Usuário preenche todos os campos e clica em salvar
6. Sistema valida as informações de acordo com as regras: [RN1](#regras-de-neg%C3%93cio), [RN2](#regras-de-neg%C3%93cio)
7. Sistema exibe mensagem de sucesso turma salva com sucesso

### FLUXO ALTERNATIVO

- Registro da turma duplicada ou curso/ano/disciplina
- Sistema valida regra de negócio RN1
- Sistema exibe mensagem "Já existe uma turma com esses dados"

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. TURNO
3. [CURSO](https://github.com/paulostocker/ERPS2017/wiki/Cadastrar-Curso)
4. DISCIPLINA
5. ANO LETIVO

### REGRAS DE NEGÓCIO

(**RN1**) Validar o nome da turma:
- O sistema não deve cadastrar turma se já existir uma com o mesmo nome

(**RN2**) Validar a duplicidade de curso/ano/disciplina:
- O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso

