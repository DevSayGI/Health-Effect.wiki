# TD01

| Campo | Conteúdo |
|---|---|
| ID | TD01 |
| Nome | Aprovação de pagamento |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R6 |
| Modo de Falha Relacionado | F6 |
| Objetivo | Validar regras de aprovação |
| Pré-condição | Compra iniciada |
| Entrada | Cartão válido e saldo disponível |
| Passos | Realizar pagamento |
| Resultado Esperado | Pagamento aprovado |
| Status | Implementado |

---

# TD02

| Campo | Conteúdo |
|---|---|
| ID | TD02 |
| Nome | Pagamento recusado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R6 |
| Modo de Falha Relacionado | F6 |
| Objetivo | Validar regra de reprovação de pagamento |
| Pré-condição | Compra iniciada |
| Entrada | Cartão inválido |
| Passos | Realizar pagamento |
| Resultado Esperado | Sistema recusa pagamento |
| Status | Implementado |

---

# TD03

| Campo | Conteúdo |
|---|---|
| ID | TD03 |
| Nome | Login aprovado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R1 |
| Modo de Falha Relacionado | F1 |
| Objetivo | Validar autenticação correta |
| Pré-condição | Usuário cadastrado |
| Entrada | Email e senha válidos |
| Passos | Realizar login |
| Resultado Esperado | Acesso liberado |
| Status | Implementado |

---

# TD04

| Campo | Conteúdo |
|---|---|
| ID | TD04 |
| Nome | Login bloqueado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R1 |
| Modo de Falha Relacionado | F1 |
| Objetivo | Validar bloqueio por senha incorreta |
| Pré-condição | Usuário cadastrado |
| Entrada | Email válido e senha incorreta |
| Passos | Realizar login |
| Resultado Esperado | Sistema bloqueia acesso |
| Status | Implementado |

---

# TD05

| Campo | Conteúdo |
|---|---|
| ID | TD05 |
| Nome | Cadastro aprovado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R2 |
| Modo de Falha Relacionado | F2 |
| Objetivo | Validar cadastro com dados completos |
| Pré-condição | Tela de cadastro aberta |
| Entrada | Dados válidos |
| Passos | Enviar cadastro |
| Resultado Esperado | Usuário cadastrado |
| Status | Implementado |

---

# TD06

| Campo | Conteúdo |
|---|---|
| ID | TD06 |
| Nome | Cadastro rejeitado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R2 |
| Modo de Falha Relacionado | F2 |
| Objetivo | Validar rejeição de cadastro incompleto |
| Pré-condição | Tela de cadastro aberta |
| Entrada | Campo obrigatório vazio |
| Passos | Enviar cadastro |
| Resultado Esperado | Sistema rejeita cadastro |
| Status | Implementado |

---

# TD07

| Campo | Conteúdo |
|---|---|
| ID | TD07 |
| Nome | Recuperação de senha aprovada |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R3 |
| Modo de Falha Relacionado | F3 |
| Objetivo | Validar envio de recuperação |
| Pré-condição | Usuário cadastrado |
| Entrada | Email válido |
| Passos | Solicitar recuperação |
| Resultado Esperado | Email enviado |
| Status | Implementado |

---

# TD08

| Campo | Conteúdo |
|---|---|
| ID | TD08 |
| Nome | Recuperação de senha recusada |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R3 |
| Modo de Falha Relacionado | F3 |
| Objetivo | Validar email inexistente |
| Pré-condição | Tela disponível |
| Entrada | Email inválido |
| Passos | Solicitar recuperação |
| Resultado Esperado | Sistema exibe erro |
| Status | Implementado |

---

# TD09

| Campo | Conteúdo |
|---|---|
| ID | TD09 |
| Nome | Produto adicionado ao carrinho |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R4 |
| Modo de Falha Relacionado | F4 |
| Objetivo | Validar adição de item válido |
| Pré-condição | Produto em estoque |
| Entrada | Produto válido |
| Passos | Adicionar ao carrinho |
| Resultado Esperado | Produto adicionado |
| Status | Implementado |

---

# TD10

| Campo | Conteúdo |
|---|---|
| ID | TD10 |
| Nome | Produto indisponível bloqueado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R4 |
| Modo de Falha Relacionado | F4 |
| Objetivo | Validar bloqueio sem estoque |
| Pré-condição | Produto indisponível |
| Entrada | Produto sem estoque |
| Passos | Adicionar ao carrinho |
| Resultado Esperado | Sistema bloqueia ação |
| Status | Implementado |

---

# TD11

| Campo | Conteúdo |
|---|---|
| ID | TD11 |
| Nome | Checkout aprovado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R5 |
| Modo de Falha Relacionado | F5 |
| Objetivo | Validar finalização correta |
| Pré-condição | Carrinho preenchido |
| Entrada | Dados válidos |
| Passos | Finalizar compra |
| Resultado Esperado | Pedido criado |
| Status | Implementado |

---

# TD12

| Campo | Conteúdo |
|---|---|
| ID | TD12 |
| Nome | Checkout rejeitado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R5 |
| Modo de Falha Relacionado | F5 |
| Objetivo | Validar ausência de endereço |
| Pré-condição | Carrinho preenchido |
| Entrada | Endereço vazio |
| Passos | Finalizar compra |
| Resultado Esperado | Sistema exibe erro |
| Status | Implementado |

---

# TD13

| Campo | Conteúdo |
|---|---|
| ID | TD13 |
| Nome | Busca aprovada |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R7 |
| Modo de Falha Relacionado | F7 |
| Objetivo | Validar busca válida |
| Pré-condição | Produto cadastrado |
| Entrada | Nome existente |
| Passos | Pesquisar produto |
| Resultado Esperado | Produto encontrado |
| Status | Implementado |

---

# TD14

| Campo | Conteúdo |
|---|---|
| ID | TD14 |
| Nome | Busca sem resultado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R7 |
| Modo de Falha Relacionado | F7 |
| Objetivo | Validar produto inexistente |
| Pré-condição | Sistema disponível |
| Entrada | Produto inexistente |
| Passos | Pesquisar produto |
| Resultado Esperado | Nenhum resultado encontrado |
| Status | Implementado |

---

# TD15

| Campo | Conteúdo |
|---|---|
| ID | TD15 |
| Nome | Upload aprovado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R8 |
| Modo de Falha Relacionado | F8 |
| Objetivo | Validar upload correto |
| Pré-condição | Tela de upload aberta |
| Entrada | Imagem válida |
| Passos | Enviar imagem |
| Resultado Esperado | Upload realizado |
| Status | Implementado |

---

# TD16

| Campo | Conteúdo |
|---|---|
| ID | TD16 |
| Nome | Upload rejeitado |
| Tipo | Tabela de Decisão |
| Requisito Relacionado | R8 |
| Modo de Falha Relacionado | F8 |
| Objetivo | Validar rejeição de arquivo inválido |
| Pré-condição | Tela de upload aberta |
| Entrada | Arquivo inválido |
| Passos | Enviar arquivo |
| Resultado Esperado | Sistema rejeita upload |
| Status | Implementado |