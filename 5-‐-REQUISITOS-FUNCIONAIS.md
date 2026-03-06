_******Prioridade Alta (P1)******_
***



`**RF1 — Gerenciar perfis de idosos**`
- Classificação: Funcional
- Origem (Requisitos de Negócio 1 / Histórias de Usuário 1): "Como cuidador, quero cadastrar o idoso para centralizar e controlar informações"
- Descrição (ênfase no sistema): O sistema deve permitir criar, editar e desativar perfis de idosos, armazenando dados pessoais, contatos de emergência e resumo clínico. O back-end valida e guarda os dados; a API expõe endpoints seguros para CRUD; o front-end apresenta formulários e histórico.
                                  
**Critério de aceitação (Gherkin):**

    Funcionalidade: Gerenciamento de perfis de idosos
    Cenário: Criar novo perfil de idoso com dados obrigatórios
    Dado que o usuário autenticado acessa a tela de cadastro
    Quando ele submete nome, data de nascimento, contatos e resumo clínico válidos
    Então o sistema cria o perfil e retorna código 201 e o ID do perfil
    E o perfil aparece na lista de perfis do usuário1. 
***


`**RF2 — Agendamento e compartilhamento de consultas/exames**`

- Classificação: Funcional
- Origem (RdN2): "Como familiar, quero agendar consultas e compartilhar informações com outros cuuidadores"
- Descrição e Critério de aceitação Gherkin: -  O sistema deve permitir criar agendamentos vinculados ao perfil do idoso, notificar todos os cuidadores associados e sincronizar com o painel de serviços. A API registra eventos de agendamento; o back-end envia notificações push/e-mail; o front-end exibe calendário.
***

`**RF3 e RF4- Gestão de medicação com lembretes e confirmação de administração**`
- Classificação: Funcional
- Origem (RdN3 e 4/Hdu3 e 4): "Como cuidador, quero ter um melhor controle sobre as medicações cadastradas"
- Descrição (ênfase no sistema): O sistema deve permitit cadastrar informações de medicamentos (nome,dose,frequência), gerar lembreter programados e uso de API para integração com sistemas de agendas e lembretes. O back-end mantém o histórico auditável; o front-end exibe notificações e histórico. O sistema também deve permitir upload, armazenamento seguro e compartilhamento de arquivos (PDF. IMAGENS) Vinculadas ao perfil do idoso, com controle de acesso por do cuidador. A API aceita uploads, o back-end armazena em repositório seguro e gera links com permissões.

**Critério de aceitação (Gherkin):**

    Funcionalidade: Upload de exames
    Cenário: Anexar exame e compartilhar com cuidadores
    Dado que o cuidador está no perfil do idoso
    Quando ele faz upload de um arquivo de exame e seleciona cuidadores para compartilhar
    Então o sistema armazena o arquivo e concede acesso apenas aos cuidadores selecionados
    E os cuidadores recebem notificação do novo documento
***

`**RF5 — Painel de serviços para clínicas/laboratórios**`
- Classificação: Funcional
- Origem (RdN 5 / HdU 5): "Como prestador, quero visualizar agendamentos e enviar resultados"
- Descrição (ênfase no sistema): O sistema deve oferecer um front-end de gestão para prestadores, permitindo visualizar agendamentos, confirmar atendimentos e publicar resultados vinculados ao perfil do paciente. A API expõe endpoints autenticados para integração com sistemas de gestão do prestador.

**Critério de aceitação (Gherkin):**

    Funcionalidade: Painel de prestadores
    Cenário: Prestador confirma atendimento e publica resultado (PDF/IMAGEM);
    Dado que existe um agendamento confirmado para um idoso
    Quando o prestador marca atendimento como realizado e anexa resultado,
    Então o sistema atualiza o status do agendamento e disponibiliza o resultado aos cuidadores autorizados.
***


***
