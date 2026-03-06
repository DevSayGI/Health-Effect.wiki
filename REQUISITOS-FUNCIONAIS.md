rioridade Alta (P1)
**RF1 — Gerenciar perfis de idosos**
- Classificação: Funcional
- Origem (RdN / HdU): RdN1: "Como cuidador, quero cadastrar o idoso para centralizar e controlar informações"
- Descrição (ênfase no sistema): O sistema deve permitir criar, editar e desativar perfis de idosos, armazenando dados pessoais, contatos de emergência e resumo clínico. O back-end valida e guarda os dados; a API expõe endpoints seguros para CRUD; o front-end apresenta formulários e histórico.
                                  --------------------------------------------------------------------------------------
**Critério de aceitação (Gherkin):**
Funcionalidade: Gerenciamento de perfis de idosos
  Cenário: Criar novo perfil de idoso com dados obrigatórios
    Dado que o usuário autenticado acessa a tela de cadastro
    Quando ele submete nome, data de nascimento, contatos e resumo clínico válidos
    Então o sistema cria o perfil e retorna código 201 e o ID do perfil
    E o perfil aparece na lista de perfis do usuário1. 
