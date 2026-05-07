# PE01

| Campo | Conteúdo |
|---|---|
| ID | PE01 |
| Nome | Login com credenciais válidas |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R1 |
| Modo de Falha Relacionado | F1 |
| Objetivo | Validar login com dados válidos |
| Pré-condição | Usuário cadastrado |
| Entrada | Email e senha válidos |
| Passos | Inserir credenciais e clicar em entrar |
| Resultado Esperado | Login realizado com sucesso |
| Status | Implementado |

---

# PE02

| Campo | Conteúdo |
|---|---|
| ID | PE02 |
| Nome | Login com senha inválida |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R1 |
| Modo de Falha Relacionado | F1 |
| Objetivo | Validar bloqueio de login inválido |
| Pré-condição | Usuário cadastrado |
| Entrada | Email válido e senha incorreta |
| Passos | Inserir senha inválida e clicar em entrar |
| Resultado Esperado | Sistema rejeita login |
| Status | Implementado |

---

# PE03

| Campo | Conteúdo |
|---|---|
| ID | PE03 |
| Nome | Cadastro com email válido |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R2 |
| Modo de Falha Relacionado | F2 |
| Objetivo | Validar cadastro correto |
| Pré-condição | Tela de cadastro disponível |
| Entrada | Nome, email e senha válidos |
| Passos | Preencher formulário e enviar |
| Resultado Esperado | Cadastro realizado |
| Status | Implementado |

---

# PE04

| Campo | Conteúdo |
|---|---|
| ID | PE04 |
| Nome | Cadastro sem email |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R2 |
| Modo de Falha Relacionado | F2 |
| Objetivo | Validar campo obrigatório |
| Pré-condição | Tela de cadastro disponível |
| Entrada | Campo email vazio |
| Passos | Enviar formulário incompleto |
| Resultado Esperado | Sistema exibe erro |
| Status | Implementado |

---

# PE05

| Campo | Conteúdo |
|---|---|
| ID | PE05 |
| Nome | Recuperação de senha válida |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R3 |
| Modo de Falha Relacionado | F3 |
| Objetivo | Validar recuperação de senha |
| Pré-condição | Usuário cadastrado |
| Entrada | Email válido |
| Passos | Solicitar recuperação |
| Resultado Esperado | Email enviado |
| Status | Implementado |

---

# PE06

| Campo | Conteúdo |
|---|---|
| ID | PE06 |
| Nome | Recuperação com email inválido |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R3 |
| Modo de Falha Relacionado | F3 |
| Objetivo | Validar email inexistente |
| Pré-condição | Tela de recuperação aberta |
| Entrada | Email inexistente |
| Passos | Solicitar recuperação |
| Resultado Esperado | Sistema exibe erro |
| Status | Implementado |

---

# PE07

| Campo | Conteúdo |
|---|---|
| ID | PE07 |
| Nome | Adicionar produto válido ao carrinho |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R4 |
| Modo de Falha Relacionado | F4 |
| Objetivo | Validar adição ao carrinho |
| Pré-condição | Produto disponível |
| Entrada | Produto válido |
| Passos | Clicar em adicionar ao carrinho |
| Resultado Esperado | Produto adicionado |
| Status | Implementado |

---

# PE08

| Campo | Conteúdo |
|---|---|
| ID | PE08 |
| Nome | Adicionar produto indisponível |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R4 |
| Modo de Falha Relacionado | F4 |
| Objetivo | Validar bloqueio de produto indisponível |
| Pré-condição | Produto sem estoque |
| Entrada | Produto indisponível |
| Passos | Tentar adicionar produto |
| Resultado Esperado | Sistema bloqueia ação |
| Status | Implementado |

---

# PE09

| Campo | Conteúdo |
|---|---|
| ID | PE09 |
| Nome | Finalização de compra válida |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R5 |
| Modo de Falha Relacionado | F5 |
| Objetivo | Validar checkout correto |
| Pré-condição | Carrinho com produtos |
| Entrada | Dados válidos de compra |
| Passos | Finalizar pedido |
| Resultado Esperado | Compra concluída |
| Status | Implementado |

---

# PE10

| Campo | Conteúdo |
|---|---|
| ID | PE10 |
| Nome | Finalização sem endereço |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R5 |
| Modo de Falha Relacionado | F5 |
| Objetivo | Validar obrigatoriedade do endereço |
| Pré-condição | Carrinho com produtos |
| Entrada | Endereço vazio |
| Passos | Finalizar compra |
| Resultado Esperado | Sistema exibe erro |
| Status | Implementado |

---

# PE11

| Campo | Conteúdo |
|---|---|
| ID | PE11 |
| Nome | Pagamento com cartão válido |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R6 |
| Modo de Falha Relacionado | F6 |
| Objetivo | Validar pagamento aprovado |
| Pré-condição | Pedido criado |
| Entrada | Cartão válido |
| Passos | Realizar pagamento |
| Resultado Esperado | Pagamento aprovado |
| Status | Implementado |

---

# PE12

| Campo | Conteúdo |
|---|---|
| ID | PE12 |
| Nome | Pagamento com cartão inválido |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R6 |
| Modo de Falha Relacionado | F6 |
| Objetivo | Validar rejeição de pagamento |
| Pré-condição | Pedido criado |
| Entrada | Cartão inválido |
| Passos | Realizar pagamento |
| Resultado Esperado | Pagamento recusado |
| Status | Implementado |

---

# PE13

| Campo | Conteúdo |
|---|---|
| ID | PE13 |
| Nome | Busca de produto existente |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R7 |
| Modo de Falha Relacionado | F7 |
| Objetivo | Validar busca correta |
| Pré-condição | Produto cadastrado |
| Entrada | Nome válido do produto |
| Passos | Pesquisar produto |
| Resultado Esperado | Produto encontrado |
| Status | Implementado |

---

# PE14

| Campo | Conteúdo |
|---|---|
| ID | PE14 |
| Nome | Busca de produto inexistente |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R7 |
| Modo de Falha Relacionado | F7 |
| Objetivo | Validar resposta para produto inexistente |
| Pré-condição | Sistema disponível |
| Entrada | Produto inexistente |
| Passos | Pesquisar produto |
| Resultado Esperado | Nenhum resultado encontrado |
| Status | Implementado |

---

# PE15

| Campo | Conteúdo |
|---|---|
| ID | PE15 |
| Nome | Upload de imagem válida |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R8 |
| Modo de Falha Relacionado | F8 |
| Objetivo | Validar upload correto |
| Pré-condição | Tela de upload aberta |
| Entrada | Imagem JPG válida |
| Passos | Enviar imagem |
| Resultado Esperado | Upload realizado |
| Status | Implementado |

---

# PE16

| Campo | Conteúdo |
|---|---|
| ID | PE16 |
| Nome | Upload de arquivo inválido |
| Tipo | Partição de Equivalência |
| Requisito Relacionado | R8 |
| Modo de Falha Relacionado | F8 |
| Objetivo | Validar rejeição de arquivo inválido |
| Pré-condição | Tela de upload aberta |
| Entrada | Arquivo EXE |
| Passos | Enviar arquivo |
| Resultado Esperado | Sistema rejeita upload |
| Status | Implementado |