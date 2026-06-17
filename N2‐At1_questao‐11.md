#  Relatório de Execução de Testes — Interface de Login

## Interface testada

Tela de Login — `http://localhost:3000/login`

## Ambiente de testes

| Item             | Valor                          |
|------------------|--------------------------------|
| Ferramenta       | Robot Framework                |
| Biblioteca       | SeleniumLibrary                |
| Navegador        | Google Chrome                  |
| Ambiente         | Localhost                      |
| URL              | http://localhost:3000/login    |
| Data de execução | 23/05/2026                     |

---

## Evidências dos Casos de Teste

| Caso de Teste             | Resultado Esperado            | Resultado Obtido              | Status     |
|---------------------------|-------------------------------|-------------------------------|------------|
| CT01 — Login válido        | Login realizado com sucesso   | Login realizado com sucesso   | ✅ Aprovado |
| CT02 — Email obrigatório   | Email obrigatório             | Email obrigatório             | ✅ Aprovado |
| CT03 — Email inválido      | Email inválido                | Email inválido                | ✅ Aprovado |
| CT04 — Senha obrigatória   | Senha obrigatória             | Senha obrigatória             | ✅ Aprovado |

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
robot tests/login.robot
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4               | 4         | 0          |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.