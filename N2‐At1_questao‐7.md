# Implementação no Postman — Busca de Produto por ID

## Endpoint

**GET** `http://localhost:8080/produtos/:id`

---

## Configuração padrão da requisição

### Headers

| Key           | Value                   |
|---------------|-------------------------|
| Authorization | Bearer {{access_token}} |
| Content-Type  | application/json        |

> **Obs.:** A variável `access_token` deve ser configurada no ambiente do Postman com um token válido obtido via POST /login.

---

## Caso de Teste 01 — ID válido (produto existente)

### Path Variable

| Variável | Valor |
|----------|-------|
| id       | 1     |

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Produto retornado com sucesso");
});

pm.test("Produto possui campo nome", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("nome");
});
```

---

## Caso de Teste 02 — ID inválido (negativo)

### Path Variable

| Variável | Valor |
|----------|-------|
| id       | -1    |

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de ID inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("ID inválido");
});
```

---

## Caso de Teste 03 — ID inválido (não numérico)

### Path Variable

| Variável | Valor |
|----------|-------|
| id       | abc   |

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de ID inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("ID inválido");
});
```

---

## Caso de Teste 04 — ID zero (produto inexistente)

### Path Variable

| Variável | Valor |
|----------|-------|
| id       | 0     |

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de produto não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Produto não encontrado");
});
```

---

## Caso de Teste 05 — ID acima do limite inferior (produto existente)

### Path Variable

| Variável | Valor |
|----------|-------|
| id       | 2     |

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Produto retornado com sucesso");
});
```