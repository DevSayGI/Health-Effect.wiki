5 ‐ REQUISITOS FUNCIONAIS

Prioridade Alta (P1)

RF1 — Gerenciar perfis de idosos

Classificação: Funcional

Origem (Requisitos de Negócio 1 / Histórias de Usuário 1):
“Como cuidador, quero cadastrar o idoso para centralizar e controlar informações.”

Descrição:
O sistema deve permitir criar, editar e desativar perfis de idosos, armazenando dados pessoais, contatos de emergência e resumo clínico.

Critério de Aceitação (Gherkin)

Funcionalidade: Gerenciamento de perfis de idosos

Cenário: Criar novo perfil de idoso com dados obrigatórios

Dado que o usuário autenticado acessa a tela de cadastro

Quando ele informa nome, data de nascimento, contatos e resumo clínico válidos e confirma o cadastro

Então uma mensagem de confirmação deve ser exibida ao usuário

E o novo perfil do idoso deve aparecer na lista de perfis cadastrados

⸻

RF2 — Agendamento e compartilhamento de consultas/exames

Classificação: Funcional

Origem (RdN2):
“Como familiar, quero agendar consultas e compartilhar informações com outros cuidadores.”

Descrição:
O sistema deve permitir criar agendamentos vinculados ao perfil do idoso e compartilhar essas informações com cuidadores autorizados.

Critério de Aceitação (Gherkin)

Funcionalidade: Agendamento de consultas e exames

Cenário: Agendar consulta e compartilhar com cuidadores

Dado que o cuidador está autenticado e acessa o perfil de um idoso

Quando ele agenda uma consulta e seleciona os cuidadores para compartilhamento

Então a consulta deve aparecer no calendário do idoso

E os cuidadores selecionados devem conseguir visualizar o agendamento

⸻

RF3 e RF4 — Gestão de medicação com lembretes e confirmação de administração

Classificação: Funcional

Origem (RdN3 e RdN4 / HU3 e HU4):
“Como cuidador, quero ter um melhor controle sobre as medicações cadastradas.”

Descrição:
O sistema deve permitir cadastrar informações dos medicamentos, controlar horários, registrar administrações e anexar exames e documentos relacionados ao perfil do idoso.

Critério de Aceitação (Gherkin)

Funcionalidade: Upload de exames

Cenário: Anexar exame e compartilhar com cuidadores

Dado que o cuidador está visualizando o perfil do idoso

Quando ele realiza o upload de um exame e seleciona os cuidadores autorizados

Então o exame deve aparecer na lista de documentos do perfil do idoso

E apenas os cuidadores selecionados devem conseguir visualizar o documento

⸻

RF5 — Painel de serviços para clínicas/laboratórios

Classificação: Funcional

Origem (RdN5 / HU5):
“Como prestador, quero visualizar agendamentos e enviar resultados.”

Descrição:
O sistema deve oferecer uma área para clínicas e laboratórios visualizarem agendamentos, confirmarem atendimentos e disponibilizarem resultados de exames.

Critério de Aceitação (Gherkin)

Funcionalidade: Painel de prestadores

Cenário: Prestador confirma atendimento e publica resultado

Dado que existe um agendamento confirmado para um idoso

Quando o prestador registra o atendimento como realizado e anexa o resultado

Então o agendamento deve ser exibido como realizado no painel

E os cuidadores autorizados devem conseguir visualizar o resultado anexado