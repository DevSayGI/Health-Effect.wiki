
***
Este relatório apresenta o plano de qualidade do software desenvolvido no projeto cujo objetivo é apoiar o cuidado familiar compartilhado da saúde de idosos. A avaliação da qualidade baseia-se no modelo ISO/IEC 25010, que define características e subcaracterísticas para analisar a qualidade de produtos de software.
O foco do sistema é oferecer uma solução simples, confiável e acessível, que permita o gerenciamento de informações relacionadas à saúde do idoso, como consultas, medicamentos e exames, por meio de uma aplicação com front end, back end e API.
***
### ``1 INDICE DOS ATRIBUTOS E QUALIDADES RELEVANTES``

Considerando o escopo do projeto e o contexto de uso (família e cuidadores), foram selecionados os seguintes atributos de qualidade do modelo ISO/IEC 25010:

1. Funcionalidade (Adequação funcional):
Este atributo é essencial, pois o sistema deve cumprir corretamente as funções propostas, como cadastro de idosos, controle de medicamentos e acompanhamento de consultas, sem comportamentos incorretos ou incompletos.

2. Usabilidade:
A usabilidade é crítica, considerando que parte dos usuários pode incluir idosos ou familiares com baixo nível de familiaridade tecnológica. O sistema deve ser intuitivo, simples e de fácil aprendizado.

3. Confiabilidade:
Informações de saúde são sensíveis e não podem ser perdidas. O sistema deve manter seu funcionamento adequado, mesmo diante de falhas comuns, garantindo integridade e disponibilidade dos dados.

4. Segurança:
O sistema lida com dados pessoais e de saúde, exigindo controle de acesso, proteção contra acessos não autorizados e confidencialidade das informações.

5. Eficiência de desempenho:
O sistema deve responder rapidamente às ações do usuário, principalmente em consultas de dados essenciais, evitando lentidão que prejudique a experiência de uso.

6. Manutenibilidade:
Como se trata de um sistema com evolução contínua, é importante que o código seja organizado e de fácil manutenção, permitindo correções e melhorias futuras.

7. Portabilidade:
O sistema deve funcionar corretamente em diferentes navegadores e dispositivos, garantindo acesso tanto em computadores quanto em dispositivos móveis.

DEFINIÇÃO DE METAS QUANTITATIVAS OU CRITÉRIOS MENSURÁVEIS:

<img width="773" height="388" alt="image" src="https://github.com/user-attachments/assets/ddf706d4-6949-46d0-a18a-3ed136b85b6f" />

### ``METODOLOGIA PARA VALIDAÇÃO DO ÍNDICE OBTIDO``

A validação da qualidade será realizada por meio de:

* Testes funcionais baseados em casos de uso
* Avaliação de usabilidade com usuários simulados
* Testes manuais de segurança e autenticação
* Análise de desempenho por observação do tempo de resposta
* Revisão de código e uso de métricas de qualidade
* Testes em diferentes navegadores e dispositivos

Os resultados de cada métrica serão comparados com as metas definidas, permitindo a avaliação do nível de qualidade atingido pelo sistema.

DESCRIÇÃO DAS MÉTRICAS UTILIZADAS:

* Taxa de sucesso funcional: percentual de funcionalidades executadas corretamente
* Tempo médio de execução de tarefas: medido manualmente
* Tempo de resposta: observado em operações comuns
* Número de falhas encontradas: durante os testes
* Cobertura de autenticação: proporção de rotas protegidas
* Complexidade do código: análise qualitativa do código-fonte

FERRAMENTAS DE PROCEDIMENTOS DE MEDIÇÃO:

Ferramentas e procedimentos viáveis no projeto acadêmico:

* Testes manuais de funcionalidade
* Testes exploratórios de usabilidade
* Análise visual da interface
* Revisão de código em ambiente de desenvolvimento
* Testes em navegadores distintos

### `MÉTODOS RECOMENDÁVEIS, PORÉM NÇAO VIÁVEIS NO NO PROJETO ACADÊMICO`

Em um cenário profissional, outros métodos poderiam ser aplicados, embora não sejam viáveis no contexto da disciplina:

* Testes automatizados de carga e estresse
* Ferramentas profissionais de análise estática de código (ex.: SonarQube)
* Testes de segurança avançados (pentest)
* Avaliação de usabilidade com usuários reais do público-alvo
* Monitoramento contínuo de desempenho em produção

