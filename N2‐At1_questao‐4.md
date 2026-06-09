# Relatório de Execução de Testes — API de Login

## Endpoint testado

**POST /login**

## Ambiente de testes

| Item             | Valor                     |
|------------------|---------------------------|
| Ferramenta       | Postman                   |
| Ambiente         | Local (localhost)         |
| Base URL         | http://localhost:8080     |
| Data de execução | 23/05/2026                |

---

## Casos de Teste e Evidências

### CT01 — Login com dados válidos

- **Resultado esperado:** 200 — Login realizado com sucesso
- **Resultado obtido:** 200 — Login realizado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 3600,
    "usuario": {
      "idUsuario": "a1b2c3d4",
      "email": "usuario@email.com"
    }
  }
}
```

---

### CT02 — Email inválido

- **Resultado esperado:** 400 — Email inválido
- **Resultado obtido:** 400 — Email inválido
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-05-23T10:16:10Z"
}
```

---

### CT03 — Senha inválida

- **Resultado esperado:** 400 — Senha inválida
- **Resultado obtido:** 400 — Senha inválida
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "erro",
  "mensagem": "Senha inválida",
  "codigoErro": "SENHA_INVALIDA",
  "timestamp": "2026-05-23T10:16:45Z"
}
```

---

### CT04 — Credenciais inválidas (email inexistente)

- **Resultado esperado:** 401 — Credenciais inválidas
- **Resultado obtido:** 401 — Credenciais inválidas
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-23T10:17:20Z"
}
```

---

### CT05 — Credenciais inválidas (senha incorreta)

- **Resultado esperado:** 401 — Credenciais inválidas
- **Resultado obtido:** 401 — Credenciais inválidas
- **Status:** ✅ Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-23T10:17:55Z"
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint POST /login, sem divergências entre resultado obtido e resultado esperado.