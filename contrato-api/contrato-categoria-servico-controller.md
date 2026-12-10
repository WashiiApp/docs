# CONTRATO - CATEGORIA_SERVICO_CONTROLLER

Consulta as categorias de serviço disponíveis.

## Consulta

`GET /categorias-servicos`

- **Request:** Sem parâmetros ou corpo.
- **Response:**
  - **Sucesso:** `200 OK` — lista de objetos `{ "id": "UUID", "nome": "" }`.
  - **Erros:** `500 Internal Server Error` (erro interno inesperado).
