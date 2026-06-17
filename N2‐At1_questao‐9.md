# Modelagem de Teste de Interface — Tabela de Decisão

## Interface Testada

Tela de Login — `http://localhost:3000/login`

---

## Tabela de Decisão

| Condição / Regra               | CT01 | CT02 | CT03 | CT04 |
|-------------------------------|------|------|------|------|
| R1 — Email preenchido          | S    | N    | S    | S    |
| R2 — Email válido (contém @)   | S    | —    | N    | S    |
| R3 — Senha preenchida (≥ 8 car)| S    | S    | S    | N    |
| **Resultado esperado**         | Login realizado | Email obrigatório | Email inválido | Senha obrigatória |

---

## Casos de Teste Derivados

### CT01 — Todos os campos válidos

| Campo | Valor               |
|-------|---------------------|
| Email | usuario@email.com   |
| Senha | 12345678            |

**Resultado esperado:** Login realizado com sucesso.

---

### CT02 — Email não preenchido

| Campo | Valor               |
|-------|---------------------|
| Email | (vazio)             |
| Senha | 12345678            |

**Resultado esperado:** Email obrigatório.

---

### CT03 — Email inválido (sem @)

| Campo | Valor               |
|-------|---------------------|
| Email | usuarioemail.com    |
| Senha | 12345678            |

**Resultado esperado:** Email inválido.

---
---

### CT04 — Senha não preenchida

| Campo | Valor               |
|-------|---------------------|
| Email | usuario@email.com   |
| Senha | (vazio)             |

**Resultado esperado:** Senha obrigatória.