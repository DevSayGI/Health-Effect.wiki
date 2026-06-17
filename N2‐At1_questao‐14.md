# Relatório de Execução de Testes — Interface de Carrinho de Compras

##  Interface testada

Tela de Carrinho de Compras — `http://localhost:3000/carrinho`

## Ambiente de testes

| Item             | Valor                               |
|------------------|-------------------------------------|
| Ferramenta       | Robot Framework                     |
| Biblioteca       | SeleniumLibrary                     |
| Navegador        | Google Chrome                       |
| Ambiente         | Localhost                           |
| URL              | http://localhost:3000/carrinho      |
| Data de execução | 23/05/2026                          |

---

## Evidências dos Casos de Teste

| Caso de Teste                   | Resultado Esperado                      | Resultado Obtido                        | Status     |
|---------------------------------|-----------------------------------------|-----------------------------------------|------------|
| CT01 — Quantidade válida         | Quantidade atualizada com sucesso       | Quantidade atualizada com sucesso       | ✅ Aprovado |
| CT02 — Quantidade zero           | Quantidade deve ser maior que zero      | Quantidade deve ser maior que zero      | ✅ Aprovado |
| CT03 — Quantidade negativa       | Quantidade deve ser maior que zero      | Quantidade deve ser maior que zero      | ✅ Aprovado |
| CT04 — Quantidade com texto      | Quantidade inválida                     | Quantidade inválida                     | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

| Arquivo      | Descrição                              | Link                                     |
|--------------|----------------------------------------|------------------------------------------|
| report.html  | Resumo executivo da execução dos testes| [Abrir report.html](./report.html)       |
| log.html     | Log detalhado da execução dos testes   | [Abrir log.html](./log.html)             |
| output.xml   | Resultado bruto da execução dos testes | [Abrir output.xml](./output.xml)         |

---

## Comando de execução utilizado

```bash
robot tests/carrinho.robot
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4               | 4         | 0          |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de carrinho de compras, sem divergências entre os resultados esperados e os resultados obtidos.