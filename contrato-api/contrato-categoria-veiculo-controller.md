# CONTRATO - CATEGORIA_VEICULO_CONTROLLER

Consulta as categorias de veículo disponíveis.

## Consulta

`GET /categorias-veiculos`

- **Request:** Sem parâmetros ou corpo.
- **Response:**
  - **Sucesso:** `200 OK` — lista de objetos `{ "id": "UUID", "nome": "" }`.
  - **Erros:** `500 Internal Server Error` (erro interno inesperado).
