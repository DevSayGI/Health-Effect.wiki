# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

**POST /login**

---

## Partições de Equivalência — Campo de Email

| Índice | Partição         | Descrição                              | Resultado Esperado     |
|--------|------------------|----------------------------------------|------------------------|
| P1     | Email inválido   | Email sem o caractere @                | Email inválido         |
| P2     | Email válido     | Email no formato correto               | Login realizado        |
| P3     | Email inexistente| Email válido mas não cadastrado        | Credenciais inválidas  |

## Partições de Equivalência — Campo de Senha

| Índice | Partição         | Descrição                              | Resultado Esperado     |
|--------|------------------|----------------------------------------|------------------------|
| P4     | Senha curta      | Senha com menos de 8 caracteres        | Senha inválida         |
| P5     | Senha correta    | Senha com 8 ou mais caracteres         | Login realizado        |
| P6     | Senha incorreta  | Senha válida porém não corresponde     | Credenciais inválidas  |

---

## Casos de Teste

### CT01 — Partição P1: Email inválido

```json
{
  "email": "usuarioemail.com",
  "senha": "12345678"
}
```

**Resultado esperado:** Email inválido

---

### CT02 — Partição P3: Email inexistente

```json
{
  "email": "naoexiste@email.com",
  "senha": "12345678"
}
```

**Resultado esperado:** Credenciais inválidas

---

### CT03 — Partição P4: Senha curta

```json
{
  "email": "usuario@email.com",
  "senha": "123"
}
```

**Resultado esperado:** Senha inválida

---

### CT04 — Partição P6: Senha incorreta

```json
{
  "email": "usuario@email.com",
  "senha": "senhaerrada"
}
```

**Resultado esperado:** Credenciais inválidas

---

### CT05 — Partições P2 e P5: Dados válidos

```json
{
  "email": "usuario@email.com",
  "senha": "12345678"
}
```

**Resultado esperado:** Login realizado com sucesso