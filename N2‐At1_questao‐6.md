# Documentação da API — Busca de Produto por ID

## Endpoint

**GET /produtos/{id} **

## Descrição

Retorna os dados de um produto cadastrado no sistema a partir do seu identificador único.

---

## Requisição

### Headers

| Key           | Value              |
|---------------|--------------------|
| Authorization | Bearer {token}     |
| Content-Type  | application/json   |

### Parâmetros de Path

| Parâmetro | Tipo    | Obrigatório | Descrição                    |
|-----------|---------|-------------|------------------------------|
| id        | inteiro | Sim         | Identificador único do produto |

---

## Respostas

### 200 — Produto retornado com sucesso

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

### 400 — ID inválido

```json
{
  "status": "erro",
  "mensagem": "ID inválido",
  "codigoErro": "ID_INVALIDO",
  "timestamp": "2026-05-23T10:15:30Z"
}
```

### 401 — Não autorizado

```json
{
  "status": "erro",
  "mensagem": "Não autorizado",
  "codigoErro": "NAO_AUTORIZADO",
  "timestamp": "2026-05-23T10:15:30Z"
}
```

### 404 — Produto não encontrado

```json
{
  "status": "erro",
  "mensagem": "Produto não encontrado",
  "codigoErro": "PRODUTO_NAO_ENCONTRADO",
  "timestamp": "2026-05-23T10:15:30Z"
}
```