# DESCRIÇÃO

Transfere o aluno para outra turma

# ATORES

Secretaria

# PRÉ-CONDIÇÕES

- Cadastro Aluno
- Cadastro Turma

# FLUXO PRINCIPAL

1. Usuário acessa tela de transferência de turma
2. Sistema mostra a seleção de turmas
3. Usuário seleciona turma desejada
4. Sistema vai exibir alunos naquela turma
5. Usuário seleciona consulta de alunos
6. Sistema exibe tela de consulta de alunos daquele curso
7. Usuário seleciona aluno(s) a serem enturmados e clica no botão enturmar
8. Usuário cancela enturmação anterior e mensalidade vinculada
9. Validar RN1 (Validar limite de alunos por turma)
10. Sistema fecha a tela de consulta de alunos
11. Sistema vai atualizar a tela de transferência
12. Sistema atualiza o total de alunos matriculados

# FLUXO ALTERNATIVOS

Fluxo alternativo - Após transferência

- Gerar novas mensalidade

# ESTRUTURA DE DADOS

### ENTURMAÇÃO

- TURMA ANTERIOR
- TURMA NOVA
- ALUNO

# REGRAS DE NEGÓCIO

**(RN1) Validar limite de alunos por turma**

- Sistema deve consultar o limite de alunos por turma
- Se o limite for ultrapassado, não permitir transferência