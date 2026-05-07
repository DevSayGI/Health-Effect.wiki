# Modelo de Caso de Teste

## Objetivo

Padronizar a documentação dos casos de teste do projeto.

---

# Estrutura do Caso de Teste

| Campo | Descrição |
|---|---|
| ID | Identificador único do teste |
| Nome | Nome resumido do teste |
| Tipo | Técnica utilizada |
| Requisito Relacionado | Requisito validado |
| Modo de Falha Relacionado | Falha controlada |
| Objetivo | Objetivo do teste |
| Pré-condição | Condições necessárias |
| Entrada | Dados de entrada |
| Passos | Execução do teste |
| Resultado Esperado | Resultado correto esperado |
| Status | Pendente, Implementado, etc |

---

# Técnicas Utilizadas

## Partição de Equivalência
Divide entradas válidas e inválidas em grupos equivalentes.

## Análise de Valor de Borda
Testa limites mínimos e máximos dos dados.

## Tabela de Decisão
Valida combinações de regras e condições.

---

# Padrão de Identificação

| Prefixo | Significado |
|---|---|
| PE | Partição de Equivalência |
| VB | Valor de Borda |
| TD | Tabela de Decisão |

Exemplos:
- PE01
- VB01
- TD01