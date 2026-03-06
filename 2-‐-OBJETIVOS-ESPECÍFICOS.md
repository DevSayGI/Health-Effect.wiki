 `1 - Perfil do paciente:`

  **Objetivo**

 Mostrar dados como nome, tipo de perfil do paciente (CID), consultas realizadas/ agendadas e exames.

 Tipo: Funcional.

 Atividade: Permitir a administração de dados do paciente assim como o compartilhamento de informações cruciais.

 Sistema: CRUD + ativação/desativação, Frontend/layout da tela com dados pessoais, contatos de emergência e resumo clínico.

 Resultado esperado: Todas as informações do idoso ficam num só lugar, fáceis de atualizar e consultar.
***

`2 - Notificações e lembretes:`

 **Objetivo**

 Notificar cuidadores associados a cada criação/alteração/cancelamento de agendamento (push/e‑mail), com preferências por usuário e rastreio de entrega.

 Tipo: Funcional e Não Funcional.

 Atividade: Notificações por aplicativo e/ou e mail quando um agendamento é criado, alterado ou
cancelado.

 Sistema: Cenário - Notificar cuidadores ao criar agendamento dado cuidadores vinculados a um idoso quando um novo agendamento é criado então todos recebem   notificação com data/hora/local e link do evento.

 Resultado esperado: Todos ficam informados rapidamente sobre o que mudou.
***

`3 - Sincronização cuidador + prestador:`

**Objetivo**

 Sincronizar agendamentos com o painel de prestadores, garantindo propagação rápida de estado (confirmado/realizado/cancelado).

 Tipo: Funcional e Não Funcional. 

 Sistema:  Frontend/layout informativo + interação de resposta ao backend.

 Resultado esperado: Melhor administração dos agendamentos, consulta e exames.
***

` 4 - Integração de agendas em API externas:`

**Objetivo**

 Assinar a agenda em calendários como Google e Outlook; Integrar lembretes e eventos a agendas externas via iCalendar e webhooks (assinatura de feed + callbacks).

 Tipo: Funcional e Não Funcional.

 Atividade: O sistema integra via iCalendar (feed .ics) e webhooks para eventos/lembretes.  

 Sistema: Integração API método GET e POST

 Resultado esperado: O administrador consegue autenticar em contas para sincronizar as agendas em contas da  Google e/ou Microsoft.
***


` 5 - Painel do prestador:`

**Objetivo**

 Disponibilizar um painel para prestadores (clínicas/labs) visualizarem sua agenda, confirmarem atendimentos e publicarem resultados vinculados ao                   paciente.

 Tipo: Funcional.

 Atividade: Os prestadores visualizem/confirmem atendimentos e publiquem resultados.

 Sistema: Frontend/layout informativo + interação de resposta ao backend.

 Resultado esperado: Entrega de resultados mais rápida e integrada ao cuidado familiar. 
***


` 6 - Segurança e privacidade (LGPD):`

**Objetivo**

 Assegurar segurança e privacidade conforme LGPD.

 Tipo: Não funcional.

 Atividade: Atributos de segurança, conformidade, confidencialidade e proteção de dados.

 Resultado esperado: Confiança de que os dados do idoso estão seguros e em conformidade com a lei.
 





