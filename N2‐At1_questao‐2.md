# Documentação da API — Login de Usuário

## Endpoint

**POST /login**

## Descrição

Responsável pela autenticação de usuários cadastrados no sistema. Retorna um token de acesso em caso de sucesso.

---

## Requisição

### Headers

| Key          | Value            |
|--------------|------------------|
| Content-Type | application/json |

### Body

```json
{
  "email": "string",
  "senha": "string"
}
```

---

## Respostas

### 200 — Login realizado com sucesso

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

### 400 — Email inválido

```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-05-23T10:15:30Z"
}
```

### 400 — Senha inválida

```json
{
  "status": "erro",
  "mensagem": "Senha inválida",
  "codigoErro": "SENHA_INVALIDA",
  "timestamp": "2026-05-23T10:15:30Z"
}
```

### 401 — Credenciais inválidas

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-23T10:15:30Z"
}
```