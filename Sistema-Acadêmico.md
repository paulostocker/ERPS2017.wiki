# Instruções:
### (Desenvolver o diagrama de casos de uso e a descrição detalhada de cada caso de uso)


Durante as entrevistas com pessoas envolvidas na gestão de uma instituição de ensino médio, foram levantadas as seguintes informações:

Os funcionários da secretaria do colégio mantêm o cadastro de alunos, disciplinas, turmas, professores e dos responsáveis acadêmicos pelos alunos. No início de cada ano letivo esses funcionários efetuam a enturmação dos alunos, processo durante o qual os alunos são incluídos em turmas previamente cadastradas. Durante o processo de enturmação, o usuário pode, opcionalmente, gerar as mensalidades do aluno para o ano todo. No final do processo de lançamento de mensalidades, usuário deve escolher se deseja imprimir o carnê do aluno ou se deseja enviá-lo por e-mail.

Durante o ano letivo, os alunos podem requerer a mudança de turma. Neste caso, a secretária deve cancelar enturmação anterior, cancelando também as mensalidades vinculadas. Em seguida, é feita uma nova enturmação e, opcionalmente, a geração de novas mensalidades. No final do processo de lançamento de mensalidades, usuário deve escolher se deseja imprimir o carnê do aluno ou se deseja enviá-lo por e-mail.

Os funcionários do departamento financeiro são responsáveis por manter a ficha financeira do aluno (e do seu responsável financeiro). Caso usuários da secretaria não efetuem a inclusão das mensalidades durante o processo de enturmação, os usuários do departamento financeiro podem executar esse processo posteriormente. No final do processo de lançamento de mensalidades, usuário deve escolher se deseja imprimir o carnê do aluno ou se deseja enviá-lo por e-mail.

Os funcionários do departamento financeiro também são responsáveis por fazer a integração entre o sistema da empresa e o extrato disponibilizado pelo banco. Ao final deste processo, usuário tem opção de imprimir o relatório de consolidação bancária.

A gerência financeira possui acesso a todos os recursos do sistema dos outros usuários do departamento, porém pode ainda efetuar o cancelamento de mensalidades não pagas e o relançamento das mesmas.

Mensalidades podem ser pagas na própria escola. O pagamento em si ocorre no caixa do departamento financeiro. Durante esse processo, a caixa recebe o pagamento, efetua baixa da mensalidade no sistema e escolhe a forma de pagamento, a qual pode ser à vista em dinheiro, à vista no cartão de débito ou a prazo no cartão de crédito. No final do processo é feita a impressão do recibo de pagamento.

Mensalidades em atraso são recebidas apenas pela gerência financeira. No fim do processo de negociação da dívida, gerente imprime o recibo de pagamento e o entrega ao aluno ou seu responsável financeiro.

Os professores terão acesso via Internet para efetuar a digitação de notas das avaliações e dos trabalhos, assim como para lançar as datas dos mesmos.

Os alunos terão acesso via Internet para consultar as notas, acessar a agenda das avaliações e consultar o extrato financeiro de suas mensalidades.

O sistema deve permitir a impressão dos seguintes relatórios: ficha acadêmica do aluno, ficha financeira do aluno, relação de alunos por turma e extrato financeiro das mensalidades.
