# VB01

| Campo | Conteúdo |
|---|---|
| ID | VB01 |
| Nome | Senha com tamanho mínimo |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R1 |
| Modo de Falha Relacionado | F1 |
| Objetivo | Validar limite mínimo de senha |
| Pré-condição | Tela de cadastro disponível |
| Entrada | Senha com 8 caracteres |
| Passos | Inserir senha mínima permitida |
| Resultado Esperado | Senha aceita |
| Status | Implementado |

---

# VB02

| Campo | Conteúdo |
|---|---|
| ID | VB02 |
| Nome | Senha abaixo do limite |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R1 |
| Modo de Falha Relacionado | F1 |
| Objetivo | Validar tamanho mínimo da senha |
| Pré-condição | Tela de cadastro disponível |
| Entrada | Senha com 7 caracteres |
| Passos | Inserir senha menor que o permitido |
| Resultado Esperado | Sistema rejeita senha |
| Status | Implementado |

---

# VB03

| Campo | Conteúdo |
|---|---|
| ID | VB03 |
| Nome | Senha no limite mínimo |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R1 |
| Modo de Falha Relacionado | F1 |
| Objetivo | Validar senha mínima aceita |
| Pré-condição | Tela de cadastro disponível |
| Entrada | Senha com 8 caracteres |
| Passos | Inserir senha válida |
| Resultado Esperado | Sistema aceita senha |
| Status | Implementado |

---

# VB04

| Campo | Conteúdo |
|---|---|
| ID | VB04 |
| Nome | Senha acima do limite máximo |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R1 |
| Modo de Falha Relacionado | F1 |
| Objetivo | Validar limite máximo de senha |
| Pré-condição | Tela de cadastro disponível |
| Entrada | Senha com 51 caracteres |
| Passos | Inserir senha acima do limite |
| Resultado Esperado | Sistema rejeita senha |
| Status | Implementado |

---

# VB05

| Campo | Conteúdo |
|---|---|
| ID | VB05 |
| Nome | Nome no tamanho mínimo |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R2 |
| Modo de Falha Relacionado | F2 |
| Objetivo | Validar nome mínimo permitido |
| Pré-condição | Tela de cadastro disponível |
| Entrada | Nome com 3 caracteres |
| Passos | Inserir nome mínimo |
| Resultado Esperado | Cadastro aceito |
| Status | Implementado |

---

# VB06

| Campo | Conteúdo |
|---|---|
| ID | VB06 |
| Nome | Nome abaixo do mínimo |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R2 |
| Modo de Falha Relacionado | F2 |
| Objetivo | Validar rejeição de nome curto |
| Pré-condição | Tela de cadastro disponível |
| Entrada | Nome com 2 caracteres |
| Passos | Inserir nome inválido |
| Resultado Esperado | Sistema rejeita cadastro |
| Status | Implementado |

---

# VB07

| Campo | Conteúdo |
|---|---|
| ID | VB07 |
| Nome | Quantidade mínima de produto |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R4 |
| Modo de Falha Relacionado | F4 |
| Objetivo | Validar quantidade mínima permitida |
| Pré-condição | Produto disponível |
| Entrada | Quantidade igual a 1 |
| Passos | Adicionar produto |
| Resultado Esperado | Produto adicionado |
| Status | Implementado |

---

# VB08

| Campo | Conteúdo |
|---|---|
| ID | VB08 |
| Nome | Quantidade zero de produto |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R4 |
| Modo de Falha Relacionado | F4 |
| Objetivo | Validar bloqueio de quantidade inválida |
| Pré-condição | Produto disponível |
| Entrada | Quantidade igual a 0 |
| Passos | Adicionar produto |
| Resultado Esperado | Sistema rejeita ação |
| Status | Implementado |

---

# VB09

| Campo | Conteúdo |
|---|---|
| ID | VB09 |
| Nome | Valor mínimo de pagamento |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R6 |
| Modo de Falha Relacionado | F6 |
| Objetivo | Validar pagamento mínimo permitido |
| Pré-condição | Pedido criado |
| Entrada | Valor igual a R$1 |
| Passos | Realizar pagamento |
| Resultado Esperado | Pagamento aprovado |
| Status | Implementado |

---

# VB10

| Campo | Conteúdo |
|---|---|
| ID | VB10 |
| Nome | Valor abaixo do mínimo |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R6 |
| Modo de Falha Relacionado | F6 |
| Objetivo | Validar rejeição de valor inválido |
| Pré-condição | Pedido criado |
| Entrada | Valor igual a R$0 |
| Passos | Realizar pagamento |
| Resultado Esperado | Pagamento rejeitado |
| Status | Implementado |

---

# VB11

| Campo | Conteúdo |
|---|---|
| ID | VB11 |
| Nome | Busca com 1 caractere |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R7 |
| Modo de Falha Relacionado | F7 |
| Objetivo | Validar busca mínima |
| Pré-condição | Sistema disponível |
| Entrada | Palavra com 1 caractere |
| Passos | Realizar busca |
| Resultado Esperado | Busca executada |
| Status | Implementado |

---

# VB12

| Campo | Conteúdo |
|---|---|
| ID | VB12 |
| Nome | Busca vazia |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R7 |
| Modo de Falha Relacionado | F7 |
| Objetivo | Validar busca sem texto |
| Pré-condição | Sistema disponível |
| Entrada | Campo vazio |
| Passos | Realizar busca |
| Resultado Esperado | Sistema exibe erro |
| Status | Implementado |

---

# VB13

| Campo | Conteúdo |
|---|---|
| ID | VB13 |
| Nome | Upload no tamanho máximo |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R8 |
| Modo de Falha Relacionado | F8 |
| Objetivo | Validar limite máximo de upload |
| Pré-condição | Tela de upload aberta |
| Entrada | Arquivo de 5MB |
| Passos | Realizar upload |
| Resultado Esperado | Upload aceito |
| Status | Implementado |

---

# VB14

| Campo | Conteúdo |
|---|---|
| ID | VB14 |
| Nome | Upload acima do limite |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R8 |
| Modo de Falha Relacionado | F8 |
| Objetivo | Validar rejeição de arquivo grande |
| Pré-condição | Tela de upload aberta |
| Entrada | Arquivo de 6MB |
| Passos | Realizar upload |
| Resultado Esperado | Sistema rejeita upload |
| Status | Implementado |

---

# VB15

| Campo | Conteúdo |
|---|---|
| ID | VB15 |
| Nome | Estoque mínimo disponível |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R9 |
| Modo de Falha Relacionado | F9 |
| Objetivo | Validar compra com último item |
| Pré-condição | Produto com estoque 1 |
| Entrada | Compra de 1 unidade |
| Passos | Finalizar compra |
| Resultado Esperado | Compra aprovada |
| Status | Implementado |

---

# VB16

| Campo | Conteúdo |
|---|---|
| ID | VB16 |
| Nome | Estoque abaixo do permitido |
| Tipo | Análise de Valor de Borda |
| Requisito Relacionado | R9 |
| Modo de Falha Relacionado | F9 |
| Objetivo | Validar bloqueio sem estoque |
| Pré-condição | Produto sem estoque |
| Entrada | Compra de 1 unidade |
| Passos | Finalizar compra |
| Resultado Esperado | Sistema bloqueia compra |
| Status | Implementado |