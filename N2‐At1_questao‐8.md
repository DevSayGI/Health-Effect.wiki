# Relatório de Execução de Testes — API de Busca de Produto

## Endpoint testado

**GET /produtos/{id}**

## Ambiente de testes

| Item             | Valor                     |
|------------------|---------------------------|
| Ferramenta       | Postman                   |
| Ambiente         | Local (localhost)         |
| Base URL         | http://localhost:8080     |
| Data de execução | 23/05/2026                |

---

## Casos de Teste e Evidências

### CT01 — ID válido (produto existente, id=1)

- **Resultado esperado:** 200 — Produto retornado com sucesso
- **Resultado obtido:** 200 — Produto retornado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "sucesso",
  "mensagem": "Produto retornado com sucesso",
  "dados": {
    "idProduto": 1,
    "nome": "Notebook Gamer",
    "descricao": "Notebook com placa de vídeo dedicada",
    "preco": 4599.90,
    "estoque": 12,
    "categoria": "Informática"
  }
}
```

---

### CT02 — ID inválido (negativo, id=-1)

- **Resultado esperado:** 400 — ID inválido
- **Resultado obtido:** 400 — ID inválido
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "erro",
  "mensagem": "ID inválido",
  "codigoErro": "ID_INVALIDO",
  "timestamp": "2026-05-23T10:16:10Z"
}
```

---

### CT03 — ID inválido (não numérico, id=abc)

- **Resultado esperado:** 400 — ID inválido
- **Resultado obtido:** 400 — ID inválido
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "erro",
  "mensagem": "ID inválido",
  "codigoErro": "ID_INVALIDO",
  "timestamp": "2026-05-23T10:16:45Z"
}
```

---

### CT04 — Produto inexistente (id=0)

- **Resultado esperado:** 404 — Produto não encontrado
- **Resultado obtido:** 404 — Produto não encontrado
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "erro",
  "mensagem": "Produto não encontrado",
  "codigoErro": "PRODUTO_NAO_ENCONTRADO",
  "timestamp": "2026-05-23T10:17:20Z"
}
```

---

### CT05 — ID válido (produto existente, id=2)

- **Resultado esperado:** 200 — Produto retornado com sucesso
- **Resultado obtido:** 200 — Produto retornado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "sucesso",
  "mensagem": "Produto retornado com sucesso",
  "dados": {
    "idProduto": 2,
    "nome": "Mouse Sem Fio",
    "descricao": "Mouse ergonômico com receptor USB",
    "preco": 189.90,
    "estoque": 45,
    "categoria": "Periféricos"
  }
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint GET /produtos/{id}, sem divergências entre resultado obtido e resultado esperado.