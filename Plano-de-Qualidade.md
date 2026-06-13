** Plano de Qualidade**

### Introdução

Este plano de qualidade define os atributos de qualidade que serão avaliados no sistema de acompanhamento da saúde de idosos. O objetivo é estabelecer metas mensuráveis e métodos de validação que permitam verificar se o sistema atende aos requisitos de qualidade esperados.

O plano é baseado nas características de qualidade descritas pela norma ISO/IEC 25010, adaptadas às necessidades do projeto.

### Objetivos

* Garantir a qualidade do sistema.
* Definir métricas verificáveis.
* Estabelecer procedimentos de validação.
* Apoiar a execução dos testes do projeto.

### Metas de Qualidade

Característica ISO 25010	Atributo Avaliado	Meta	Métrica	Validação
Usabilidade	Facilidade de cadastro de medicamentos	O usuário deve conseguir cadastrar um medicamento sem auxílio	Conclusão da tarefa em até 2 minutos	Teste manual com usuários da equipe utilizando navegador Google Chrome
Usabilidade	Facilidade de consulta ao histórico	O usuário deve localizar um registro médico rapidamente	Consulta realizada em até 1 minuto	Teste manual utilizando roteiro de uso
Desempenho	Tempo de carregamento	As páginas principais devem carregar rapidamente	Menor que 3 segundos	Chrome DevTools em ambiente local
Segurança	Controle de acesso	Usuários não autenticados não devem acessar páginas protegidas	100% das tentativas bloqueadas	Testes manuais de autenticação
Confiabilidade	Persistência dos dados	Os registros cadastrados devem permanecer disponíveis após novo acesso ao sistema	100% dos registros recuperados corretamente	Comparação entre dados cadastrados e exibidos
Confiabilidade	Registro de medicamentos	Medicamentos cadastrados devem aparecer corretamente na lista do usuário	100% de correspondência entre entrada e saída	Testes funcionais
Manutenibilidade	Organização do código	Código deve seguir padrão definido pela equipe	Ausência de erros críticos nas revisões	Revisão de código no GitHub
Segurança	Integridade das informações	Alterações realizadas por usuários autorizados devem ser refletidas corretamente no sistema	100% das alterações persistidas	Testes de edição e consulta

### Ambiente de Validação

Os testes serão executados em ambiente de desenvolvimento local utilizando:

* Navegador Google Chrome
* Postman para testes de API
* Robot Framework para testes automatizados
* GitHub para revisão de código
* Banco de dados do projeto

### Critérios de Aprovação

O sistema será considerado aprovado nos requisitos de qualidade quando todas as métricas definidas neste plano forem atendidas durante a execução dos testes funcionais, de integração e de interface desenvolvidos pela equipe.