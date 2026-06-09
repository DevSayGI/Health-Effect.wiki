# Modelagem de Teste de API — Análise de Valor Limite

## Endpoint

**GET /produtos/{id}**

---

## Análise de Valor Limite — Parâmetro `id`

O identificador do produto é um número inteiro positivo. Os limites analisados são:

| Índice | Valor      | Descrição                              | Resultado Esperado              |
|--------|------------|----------------------------------------|---------------------------------|
| VL1    | 0          | Abaixo do limite inferior válido       | Produto não encontrado          |
| VL2    | 1          | Limite inferior válido                 | Produto retornado com sucesso   |
| VL3    | 2          | Acima do limite inferior válido        | Produto retornado com sucesso   |
| VL4    | -1         | Valor inválido negativo                | ID inválido                     |
| VL5    | abc        | Valor não numérico                     | ID inválido                     |

---

## Casos de Teste

### CT01 — Valor Limite VL4: ID negativo

**Request:** `GET /produtos/-1`

**Resultado esperado:** 400 — ID inválido

---

### CT02 — Valor Limite VL5: ID não numérico

**Request:** `GET /produtos/abc`

**Resultado esperado:** 400 — ID inválido

---

### CT03 — Valor Limite VL1: ID zero (inexistente)

**Request:** `GET /produtos/0`

**Resultado esperado:** 404 — Produto não encontrado

---

### CT04 — Valor Limite VL2: ID no limite inferior válido

**Request:** `GET /produtos/1`

**Resultado esperado:** 200 — Produto retornado com sucesso

---

### CT05 — Valor Limite VL3: ID acima do limite inferior

**Request:** `GET /produtos/2`

**Resultado esperado:** 200 — Produto retornado com sucesso