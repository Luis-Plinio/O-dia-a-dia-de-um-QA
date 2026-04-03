#Projeto QA - Testes Manuais Funcionais
#Descrição

Este projeto tem como objetivo aplicar conceitos de Qualidade de Software (QA) utilizando testes manuais funcionais em uma aplicação de e-commerce (SwagLabs).

O trabalho envolve levantamento de requisitos, criação de User Stories, planejamento de testes e execução de cenários.

Fluxo de Trabalho
Fluxo de desenvolvimento

To Do → In Progress → In Review → Done

Ciclo de vida do bug

Aberto → Em análise → Em correção → Teste → Fechado

User Stories
Épico: Autenticação de usuário
User Story 1

Como cliente, desejo realizar login no sistema para acessar minha conta.

#Critérios de aceite:

Dado que estou na tela de login
Quando insiro usuário e senha válidos
Então devo acessar a página inicial
Dado que insiro dados inválidos
Então devo visualizar uma mensagem de erro
Épico: Compra de produtos
User Story 2

Como cliente, desejo adicionar produtos ao carrinho para realizar uma compra.

Critérios de aceite:

Dado que estou logado
Quando clico em "Adicionar ao carrinho"
Então o produto deve ser adicionado
Quando acesso o carrinho
Então devo visualizar os produtos adicionados
Mind Map (descrição)

User Story escolhida: Login

Login
Campos
Usuário
Senha
Cenários
Login válido
Login inválido
Campos vazios
Validações
Mensagem de erro
Redirecionamento correto
Plano de Testes

Escopo: Funcionalidades de login e carrinho
Tipo de teste: Manual, funcional (caixa-preta)
Nível: Sistema e aceite

Estratégia:

Testar entradas válidas e inválidas
Validar mensagens do sistema
Verificar fluxo de navegação

Riscos:

Falha na autenticação
Erros no carrinho de compras
Casos de Teste
Step-by-step 1 - Login válido
Acessar o site
Inserir usuário válido
Inserir senha válida
Clicar em login
Resultado esperado: Acesso ao sistema
Step-by-step 2 - Login inválido
Acessar o site
Inserir usuário inválido
Inserir senha inválida
Clicar em login
Resultado esperado: Exibir mensagem de erro
BDD 1 - Login com sucesso

Given que estou na página de login
When insiro credenciais válidas
Then sou redirecionado para a página inicial

BDD 2 - Adicionar produto ao carrinho

Given que estou logado
When clico em adicionar produto
Then o item é incluído no carrinho

Ciclo de Testes
Planejamento dos testes
Criação dos casos de teste
Execução dos testes
Registro de defeitos
Reteste
Finalização
Como executar
Acessar: https://www.saucedemo.com/
Utilizar:
Usuário: standard_user
Senha: secret_sauce
Executar os testes descritos
Validar resultados
Considerações finais

O projeto demonstra a aplicação prática de testes manuais funcionais, evidenciando a importância do planejamento, organização e validação de requisitos em um ambiente ágil.
