# Modelagem de Teste de Interface — Tabela de Decisão

## Interface Testada

Tela de Login — `http://localhost:3000/login`

---

<html>
<body>
<!--StartFragment-->
Condição / Regra | CT01 | CT02 | CT03
-- | -- | -- | --
Título preenchido | S | N | S
Descrição preenchida | S | S | N
Resultado esperado | Tarefa criada | Título obrigatório | Tarefa criada (descrição opcional)

<!--EndFragment-->
</body>
</html>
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

### CT04 — Senha não preenchida

| Campo | Valor               |
|-------|---------------------|
| Email | usuario@email.com   |
| Senha | (vazio)             |

**Resultado esperado:** Senha obrigatória.