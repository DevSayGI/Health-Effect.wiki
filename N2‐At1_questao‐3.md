# Implementação no Postman — Login de Usuário

## Endpoint

**POST** `http://localhost:8080/login`

---

## Configuração padrão da requisição

### Headers

| Key          | Value            |
|--------------|------------------|
| Content-Type | application/json |

### Autenticação

Não aplicável neste endpoint (o token é gerado como resultado desta chamada).

---

## Caso de Teste 01 — Login com sucesso

### Body (Request)

```json
{
  "email": "usuario@email.com",
  "senha": "12345678"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});

pm.test("Token presente na resposta", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("token");
});
```

---

## Caso de Teste 02 — Email inválido

### Body (Request)

```json
{
  "email": "usuarioemail.com",
  "senha": "12345678"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de email inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});
```

---

## Caso de Teste 03 — Senha inválida (menos de 8 caracteres)

### Body (Request)

```json
{
  "email": "usuario@email.com",
  "senha": "123"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de senha inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha inválida");
});
```

---

## Caso de Teste 04 — Credenciais inválidas (email não cadastrado)

### Body (Request)

```json
{
  "email": "naoexiste@email.com",
  "senha": "12345678"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
```

---

## Caso de Teste 05 — Credenciais inválidas (senha incorreta)

### Body (Request)

```json
{
  "email": "usuario@email.com",
  "senha": "senhaerrada"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
```