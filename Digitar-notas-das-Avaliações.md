# DESCRIÇÃO

Insere notas das avaliações dos alunos

# ATORES

- Professor

# PRÉ-CONDIÇÕES

- Cadastrar Aluno
- Cadastrar Turma
- Cadastrar Disciplina
- Cadastrar Professor

# FLUXO PRINCIPAL

1. Usuário acessa tela de inserir notas das avaliações
2. Sistema mostra a seleção de turmas na qual professor dá aula
3. Usuário seleciona a turma
4. Sistema mostra a lista de alunos com campo de digitação
5. Usuário digita notas das avaliações
6. Usuário clica no botão confirmar
7. Validar RN1 (Validar casas decimais da nota)
8. Validar RN2 (Validar valor da nota)
9. Sistema atualiza as notas dos alunos

# FLUXO ALTERNATIVOS

Fluxo alternativo - Passo 6

- Após clicar no botão confirmar e usuário identificou erro, ele pode voltar e corrigir

# ESTRUTURA DE DADOS

(Estrutura)

- ALUNO
- NOTA

# REGRAS DE NEGÓCIO

**(RN1) Validar casas decimais da nota**

- Sistema deve arredondar a nota se a nota tiver mais de duas casas decimais

**(RN2) Validar valor da nota**

- Sistema não deve permitir que a nota seja menor que zero
- Sistema não deve permitir que a nota seja maior que dez