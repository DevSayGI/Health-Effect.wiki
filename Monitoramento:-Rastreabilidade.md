# Monitoramento: Rastreabilidade

## Legenda dos Estados

| Código | Significado |
|---|---|
| P | Pendente |
| C | Em construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se aplica |

---

# Requisitos

| ID | Requisito |
|---|---|
| R1 | Permitir login de usuários |
| R2 | Permitir cadastro de usuários |
| R3 | Recuperar senha |
| R4 | Adicionar produtos ao carrinho |
| R5 | Finalizar compras |
| R6 | Processar pagamentos |
| R7 | Pesquisar produtos |
| R8 | Upload de imagens |
| R9 | Controlar estoque |
| R10 | Emitir relatórios |
| R11 | Gerenciar permissões |
| R12 | Gerar notificações |
| R13 | Calcular frete |
| R14 | Aplicar cupons |
| R15 | Gerar nota fiscal |

---

# Modos de Falha

| ID | Modo de Falha |
|---|---|
| F1 | Login inválido |
| F2 | Cadastro incompleto |
| F3 | E-mail não enviado |
| F4 | Produto duplicado |
| F5 | Total incorreto |
| F6 | Pagamento inconsistente |
| F7 | Busca incorreta |
| F8 | Upload corrompido |
| F9 | Estoque negativo |
| F10 | Produto sem preço |
| F11 | Acesso indevido |
| F12 | Relatório inconsistente |
| F13 | Notificação não enviada |
| F14 | Timeout de API |
| F15 | Perda de dados |
| F16 | CEP inválido |
| F17 | Frete incorreto |
| F18 | Favoritos não salvos |
| F19 | Pedido não exibido |
| F20 | Logout inesperado |
| F21 | Filtro incorreto |
| F22 | Dados sem criptografia |
| F23 | Layout quebrado |
| F24 | Categoria ausente |
| F25 | Nota fiscal não gerada |
| F26 | CPF inválido |
| F27 | Dados não atualizados |
| F28 | Cupom incorreto |
| F29 | Estoque desatualizado |
| F30 | Conta removida indevidamente |
| F31 | Mensagem não entregue |
| F32 | Dashboard sem carregamento |
| F33 | Busca avançada falha |
| F34 | Avaliação não salva |
| F35 | Imagem principal ausente |
| F36 | QR Code inválido |
| F37 | Token expirado |
| F38 | Exportação corrompida |
| F39 | Item removido sozinho |
| F40 | Pedido duplicado |

---

# Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T1 | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T2 | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T3 | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T4 | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T5 | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T6 | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T7 | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T8 | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - |
| T9 | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - |
| T10 | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| T11 | A | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - |
| T12 | - | A | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - |
| T13 | - | - | A | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - |
| T14 | - | - | - | A | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - |
| T15 | - | - | - | - | A | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - |
| T16 | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | C | - | - | - | - |
| T17 | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | C | - | - | - |
| T18 | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | C | - | - |
| T19 | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | C | - |
| T20 | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | C |

---

# Testes de Controle de Falha

| Teste | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25 | F26 | F27 | F28 | F29 | F30 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TF1 | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF2 | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF3 | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF4 | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF5 | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF6 | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF7 | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF8 | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| TF9 | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| TF10 | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - |
| TF11 | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - | - |
| TF12 | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - | - |
| TF13 | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - | - |
| TF14 | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - | - |
| TF15 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - | - |
| TF16 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - | - |
| TF17 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - | - |
| TF18 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - | - |
| TF19 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C | - |
| TF20 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | C |