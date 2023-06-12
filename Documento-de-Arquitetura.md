# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a diretoria da escola CEM 01 do Gama.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso
![Diagrama sem nome drawio](https://github.com/Ianmax-Ribeiro/delivery/assets/127786675/255c737d-726b-4377-a456-729ec6b9f6ba)
## 2.1 Atores de Casos de Uso


Ator | Descrição
-- | --
Adm(gerente) | O adm irá manter os dados do estabelecimento, poderá consultar os dados.
Cliente | O cliente irá registrar sua entrada e saída e poderá consultar seus dados, além dados de seus pedidos e dos produtos.
Funcionario | Pode consultar dados dos produtos, pedidos e gerar notificação para os mesmos.
Atendente | O secretário pode registrar pedidos e consultar dados dos mesmos.
## 
## 2.2 Descrições de Casos de Uso


Caso de Uso | Descrição
-- | --
UC01 - Manter produtos | Criar, alterar ou deletar um produto.
UC02 - Registrar pedidos | Registrar uma novo pedido para um cliente/usuário.
UC03 - Registrar  | Registrar uma nova suspensão para um aluno.
UC04 - Registrar notificação | Registrar notificação para aluno.
UC05 - Consultar pedido | Fazer a busca pelo o histórico de um pedido.
UC06 - Visualizar número de pedidos | Acessar o número de pedidos.
UC07 - Visualizar cardápio | Acessar o cardápio.
UC08 - Registrar entrada/saída | Registrar a hora de entrada ou saída de pedidos.
UC09 - Fazer login | Acessar funcionalidades do sistema.
# 3. Visão Lógica
## 3.1 Classe
![Diagrama sem nome drawio (1)](https://github.com/Ianmax-Ribeiro/delivery/assets/127786675/d7339b6b-4954-4375-a1e3-5b295c533446)


