# 1. Introdução
##  1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento da solução delivery.
## 1.2 Escopo
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento da lanchonete e delivery referente entregas, produtos, vendas e compras.

A gerência busca uma solução em software para suprir necessidades e corrigir erros, sendo que, deve possuir como características fundamentais a confiabilidade, a disponibilidade e a usabilidade.

O software, a ser implementado, deve monitorar as ****vendas**** (monitorando a quantidade de vendas feitas e o valor delas), ****produtos**** (monitorando a quantidade de produtos em estoque e o valor dos produtos), ****funcionários**** (monitorando o valor do salário, data de pagamento, e valor de produtos consumidos por funcionários), ****pedidos**** (listar pedidos feitos e monitorar entrega dos pedidos), ****e o gasto total ao final de cada mês****.

A solução do software não vai incluir pagamentos online. 
## 1.3 Visão geral
Este documento descreve os detalhes sobre as características do software de delivery a ser desenvolvido, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas, e por fim todos os recursos, restrições e requisitos do produto são apresentados.
# 2. Posição
## 2.1 Oportunidade de negócios
A forma como se dá o controle e gestão da lanchonete, principalmente no delivery, não se adequa mais às necessidades atuais do estabelecimento. Isso ocorre devido a um controle rudimentar e, em alguns casos, ineficiente em manter os dados relacionados e informar os responsáveis.

Nosso projeto visa solucionar este problema por meio da informatização do sistema de gerencia de produtos, vendas e pedidos.
## 2.2 Instrução do problema

### 2.2.1 Problema 01
O problema seria | a dificuldade no controle e gerenciamento das informações quanto a pedidos
-- | --
que afeta | os funcionários e os clientes.
cujo impacto é | atraso nos pedidos, falta de controle de qualidade e desperdício de produtos.
e uma boa solução seria | um controle informatizado de pedidos com integração funcionários e clientes.

### 2.2.2 Problema 02
O problema seria | a dificuldade no controle e gerenciamento das informações quanto a vendas.
-- | --
que afeta | a gerência, os funcionários.
cujo impacto é | falta de controle de estoque e vendas.
e uma boa solução seria | um controle informatizado das vendas feitas em um período.

## 2.3 Instrução de posição do produto
Para | O corpo de gerência e clientes
-- | --
que | necessitam de uma ferramenta para o controle e gerenciamento de vendas. 
o(a) | ****I_Burgue**** é um app.
que | faz o controle, a gerencia e informatização de pedidos e vendas para os clientes e para a gerência de estabelecimento.
diferente do | método tradicional feito manualmente.
nosso produto | é um alternativa eficaz e funcional para o problema já existente.

# 3 Descrições da parte interessada e do usuário
## 3.1 Resumo da parte interessada

Nome | Descrição | Responsabilidade
-- | -- | --
Equipe de desenvolvimento | Estudantes da Universidade de Brasília da disciplina de MDS. | Desenvolver e Implementar o software.
Equipe de Gestão de Projeto | Estudantes da Universidade de Brasília da disciplina de GPP. | Gerir o desenvolvimento do produto identificando o problema e apontando caminhos e soluções.
Clientes | Hamburgueria Sr. Burgue. | Disponibilizar informações sobre pedidos para os clientes e gerencia as vendas e os pedidos.

## 3.2 Principais necessidades da parte interessada

Necessidade | Prioridade | Interesses | Solução atual | Solução proposta
-- | -- | -- | -- | --
Gerir a vida acadêmica dos alunos. | Alta | Manter o controle diário de entrada/saída dos alunos e controlar as atividades acadêmicas. | Método manual e ineficiente, utilizando também o aplicativo Acadêmicos Total Pais e Filhos. | Exercer uma gerência mais eficiente da vida acadêmica dos alunos com o auxílio de um software com maior confiabilidade que o sistema anterior.
Notificar os responsáveis. | Alta | Informar os responsáveis sobre entrada/saída e vida acadêmica dos alunos | Os responsáveis recebem um SMS sobre a entrada dos alunos, mas não possuem uma forma digital de acessar o histórico do alunos. | Os responsáveis receberão um SMS informando a entrada e saída do aluno, além de uma plataforma web para acessar o histórico escolar do estudante.

# 4 Visão geral do produto
## 4.1 Perspectiva do Produto
O sistema irá oferecer uma maneira informatizada e eficiente de controlar a entrada e saída dos alunos utilizando um leitor de códigos de barra, existente na instituição. O leitor vai fazer a identificação de cada aluno através da carteirinha, dessa forma os respectivos responsáveis receberão um SMS informando o horário de entrada ou saída do aluno. Cada responsável terá acesso ao histórico escolar do aluno, que fornecerá informações como: número de faltas, boletim escolar e advertências ou suspensões.








