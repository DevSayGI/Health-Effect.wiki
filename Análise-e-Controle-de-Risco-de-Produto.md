# Análise e Controle de Risco de Produto

## Tabela FMEA

| ID | Função do Produto | Modo de Falha | Efeito da Falha | Causa Potencial | Severidade (S) | Ocorrência (O) | Detecção (D) | RPN | Ação Recomendada |
|----|-------------------|----------------|------------------|------------------|----------------|----------------|---------------|------|------------------|
| 1 | Login de usuário | Senha não validada corretamente | Usuário não consegue acessar o sistema | Erro na validação de credenciais | 8 | 5 | 4 | 160 | Criar testes unitários de autenticação |
| 2 | Cadastro de usuário | Campos obrigatórios não verificados | Cadastro incompleto no banco | Falha na validação de formulário | 7 | 6 | 4 | 168 | Implementar testes de validação |
| 3 | Recuperação de senha | E-mail de recuperação não enviado | Usuário não recupera acesso | Falha no serviço SMTP | 8 | 4 | 5 | 160 | Testar integração de envio de e-mail |
| 4 | Carrinho de compras | Produto duplicado no carrinho | Valor incorreto da compra | Erro de lógica de adição | 6 | 5 | 4 | 120 | Criar testes de manipulação do carrinho |
| 5 | Checkout | Total da compra calculado incorretamente | Cobrança errada | Falha em cálculo de desconto | 9 | 4 | 4 | 144 | Testes automatizados de cálculo |
| 6 | Pagamento | Pagamento aprovado sem confirmação bancária | Fraude ou inconsistência | Falha na API de pagamento | 10 | 3 | 5 | 150 | Validar retorno da API |
| 7 | Pesquisa de produtos | Resultado incorreto na busca | Usuário não encontra produto | Índice de busca inconsistente | 5 | 6 | 5 | 150 | Testar mecanismo de busca |
| 8 | Upload de imagem | Imagem corrompida salva | Produto exibido incorretamente | Falha no upload | 4 | 5 | 6 | 120 | Validar formatos e tamanho |
| 9 | Sistema de estoque | Estoque negativo permitido | Venda acima da disponibilidade | Falha na atualização concorrente | 9 | 5 | 5 | 225 | Testes de concorrência |
| 10 | Cadastro de produto | Produto salvo sem preço | Produto inválido no catálogo | Falha na validação | 8 | 4 | 4 | 128 | Validar campos obrigatórios |
| 11 | Login de administrador | Acesso indevido ao painel admin | Comprometimento do sistema | Falha de permissão | 10 | 3 | 5 | 150 | Testes de autorização |
| 12 | Relatório financeiro | Valores incorretos no relatório | Decisões financeiras erradas | Erro de cálculo | 9 | 4 | 5 | 180 | Testes de consistência |
| 13 | Sistema de notificações | Notificações não enviadas | Usuário perde informações | Serviço offline | 5 | 5 | 6 | 150 | Monitoramento do serviço |
| 14 | API externa | Timeout na comunicação | Funcionalidade indisponível | Instabilidade da API | 7 | 5 | 5 | 175 | Testes de timeout |
| 15 | Banco de dados | Perda de dados | Informações comprometidas | Falha de persistência | 10 | 2 | 6 | 120 | Backup e testes de recuperação |
| 16 | Cadastro de endereço | CEP inválido aceito | Entrega incorreta | Falha de validação | 6 | 5 | 4 | 120 | Testar validação de CEP |
| 17 | Sistema de frete | Frete calculado incorretamente | Cobrança indevida | Erro de integração | 7 | 4 | 5 | 140 | Testes de cálculo de frete |
| 18 | Favoritos | Produto não salvo | Perda da preferência do usuário | Erro de persistência | 4 | 5 | 5 | 100 | Testes de salvamento |
| 19 | Histórico de pedidos | Pedido não exibido | Usuário perde rastreabilidade | Consulta incorreta | 5 | 4 | 5 | 100 | Testes de consulta |
| 20 | Sessão do usuário | Logout automático inesperado | Interrupção da navegação | Expiração incorreta da sessão | 6 | 5 | 5 | 150 | Testes de sessão |
| 21 | Filtro de produtos | Filtro retorna itens errados | Navegação prejudicada | Lógica incorreta | 5 | 6 | 5 | 150 | Testar filtros |
| 22 | Cadastro de cartão | Dados não criptografados | Vazamento de dados | Falha de segurança | 10 | 2 | 6 | 120 | Testes de segurança |
| 23 | Sistema mobile | Layout quebrado em celulares | Má experiência do usuário | CSS incompatível | 5 | 6 | 4 | 120 | Testes responsivos |
| 24 | Pesquisa por categoria | Categoria não encontrada | Navegação comprometida | Erro no banco | 5 | 5 | 5 | 125 | Validar categorias |
| 25 | Geração de nota fiscal | Nota fiscal não gerada | Problema fiscal | Erro na integração | 9 | 3 | 5 | 135 | Testes de emissão |
| 26 | Cadastro de cliente | CPF inválido aceito | Dados inconsistentes | Falha de validação | 7 | 5 | 4 | 140 | Validar CPF |
| 27 | Atualização de perfil | Dados não atualizados | Informações incorretas | Erro de persistência | 5 | 4 | 5 | 100 | Testes de atualização |
| 28 | Sistema de cupons | Cupom aplicado incorretamente | Prejuízo financeiro | Falha na regra de negócio | 8 | 4 | 5 | 160 | Testar regras de desconto |
| 29 | Integração com estoque | Estoque desatualizado | Venda inconsistente | Delay na sincronização | 8 | 5 | 5 | 200 | Testes de sincronização |
| 30 | Exclusão de conta | Conta removida sem confirmação | Perda indevida de dados | Falha na confirmação | 9 | 3 | 5 | 135 | Confirmar ação crítica |
| 31 | Chat de suporte | Mensagens não entregues | Falha no atendimento | Problema websocket | 5 | 5 | 5 | 125 | Testes de comunicação |
| 32 | Dashboard | Dados não carregam | Painel inutilizável | Consulta lenta | 6 | 4 | 5 | 120 | Testes de performance |
| 33 | Busca avançada | Filtros ignorados | Resultado inconsistente | Erro de query | 5 | 5 | 5 | 125 | Testes funcionais |
| 34 | Sistema de avaliação | Nota não salva | Avaliações perdidas | Erro no banco | 4 | 5 | 5 | 100 | Testes de persistência |
| 35 | Cadastro de produto | Imagem principal ausente | Produto incompleto | Falha no upload | 5 | 4 | 5 | 100 | Validar upload obrigatório |
| 36 | Integração PIX | QR Code inválido | Pagamento falha | Erro de geração | 9 | 3 | 5 | 135 | Testes de geração PIX |
| 37 | Sistema de autenticação | Token expirado incorretamente | Usuário desconectado | Configuração errada | 6 | 5 | 5 | 150 | Testes de expiração |
| 38 | Exportação de relatório | Arquivo corrompido | Dados inutilizáveis | Falha de exportação | 6 | 4 | 5 | 120 | Testes de exportação |
| 39 | Lista de desejos | Item removido sozinho | Perda de informação | Bug de sincronização | 4 | 5 | 5 | 100 | Testes de sincronização |
| 40 | Sistema de pedidos | Pedido duplicado | Cobrança duplicada | Clique duplo/processamento duplicado | 9 | 4 | 5 | 180 | Bloquear requisições duplicadas |

---

## Matriz FMEA

### Classificação dos riscos

| Faixa de RPN | Classificação |
|---------------|----------------|
| 1 - 99 | Baixo |
| 100 - 199 | Médio |
| 200+ | Alto |

### Riscos Altos

| ID | RPN |
|----|-----|
| 9 | 225 |
| 29 | 200 |

### Riscos Médios

| IDs |
|-----|
| 1,2,3,4,5,6,7,8,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,30,31,32,33,34,35,36,37,38,39,40 |

---

## Representação Gráfica Simplificada

| Severidade ↓ / Ocorrência → | 1-3 | 4-6 | 7-10 |
|------------------------------|-----|-----|------|
| 8-10 | Alto | Alto | Crítico |
| 5-7 | Médio | Médio | Alto |
| 1-4 | Baixo | Baixo | Médio |