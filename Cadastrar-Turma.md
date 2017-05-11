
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
---
- Usuário acessa o cadastro de turmas
- Sistema exibe turmas já cadastradas
- Usuário seleciona a opção incluir
- Sistema abre a tela de inclusão com os campos: NOME, TURNO, CURSO, DISCIPLINA, ANO LETIVO
- Usuário preenche todos os campos e clica em salvar
- Sistema valida as informações de acordo com as regras: [RN1](#regras-de-neg%C3%93cio), [RN2](#regras-de-neg%C3%93cio)
- Sistema exibe mensagem de sucesso turma salva com sucesso 

### FLUXO ALTERNATIVOS
---
(Fluxo alternativo)

(Passo 1)

(Passo 2)

(Passo 3)
### ESTRUTURA DE DADOS
---
**TURMA**
1. NOME
2. TURNO
3. [CURSO](https://github.com/paulostocker/ERPS2017/wiki/Cadastrar-Curso)
4. DISCIPLINA
5. ANO LETIVO

### REGRAS DE NEGÓCIO
---
(**RN1**) Validar o nome da turma:
- O sistema não deve cadastrar turma se já existir uma com o mesmo nome
(**RN1**) Validar :

