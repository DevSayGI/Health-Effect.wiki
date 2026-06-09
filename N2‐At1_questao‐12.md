# Modelagem de Teste de Interface — Particionamento de Equivalência

## Interface Testada

Tela de Carrinho de Compras — `http://localhost:3000/carrinho`

---

## Partições de Equivalência — Campo de Quantidade

O campo de quantidade de um item no carrinho aceita apenas valores inteiros positivos.

| Índice | Partição          | Descrição                               | Resultado Esperado              |
|--------|-------------------|-----------------------------------------|---------------------------------|
| P1     | Quantidade inválida (zero)   | Valor igual a zero                 | Quantidade deve ser maior que zero |
| P2     | Quantidade inválida (negativa)| Valor negativo                    | Quantidade deve ser maior que zero |
| P3     | Quantidade inválida (texto)  | Valor não numérico                  | Quantidade inválida             |
| P4     | Quantidade válida            | Valor inteiro positivo (ex: 1, 5)   | Quantidade atualizada com sucesso |

---

## Casos de Teste

### CT01 — Partição P4: Quantidade válida

| Campo      | Valor |
|------------|-------|
| Quantidade | 3     |

**Resultado esperado:** Quantidade atualizada com sucesso.

---

### CT02 — Partição P1: Quantidade zero

| Campo      | Valor |
|------------|-------|
| Quantidade | 0     |

**Resultado esperado:** Quantidade deve ser maior que zero.

---

### CT03 — Partição P2: Quantidade negativa

| Campo      | Valor |
|------------|-------|
| Quantidade | -1    |

**Resultado esperado:** Quantidade deve ser maior que zero.

---

### CT04 — Partição P3: Quantidade com texto

| Campo      | Valor |
|------------|-------|
| Quantidade | abc   |

**Resultado esperado:** Quantidade inválida.