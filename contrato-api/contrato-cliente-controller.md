# CONTRATO - CLIENTE_CONTROLLER

Gerencia os dados do cliente, sua foto de perfil e os veículos associados. As rotas deste controller exigem `Authorization: Bearer <token>`; o cliente é identificado pelo token para verificar a titularidade.

No `PUT /clientes/{id}`, o campo `email` faz parte do request e é validado, mas o service atual não altera o e-mail; os demais campos cadastrais atualizados são cidade, estado, CPF, nome, sobrenome e telefone.

## Perfil

`GET /clientes/{id}`

- **Request:** Path `id` (UUID do cliente).
- **Response:**
  - **Sucesso:** `200 OK` — `ClienteResponse`, com `id`, `email`, `fotoPerfil`, `ativo`, `tipoUsuario`, `cidade`, `estado`, `cpf`, `sobreNome`, `primeiroNome`, `telefone`, `createdAt` e `updatedAt`.
  - **Erros:** `400 Bad Request` (`id` inválido ou `A operação só pode ser realizada pelo cliente autenticado.`); `401 Unauthorized` (token ausente ou inválido); `404 Not Found` (`Cliente não encontrado com o id = ...`).

`PUT /clientes/{id}`

- **Request:** Path `id` (UUID) e JSON:
  ```json
  { "email": "", "cidade": "", "estado": "", "cpf": "", "primeiroNome": "", "sobreNome": "", "telefone": "" }
  ```
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (validação dos campos, como `Informe um e-mail válido.`, `O CPF deve conter 11 dígitos numéricos.` ou `A operação só pode ser realizada pelo cliente autenticado.`); `401 Unauthorized`; `404 Not Found` (`Cliente não encontrado com o id = ...`); `409 Conflict` (CPF já cadastrado ou outra violação de integridade).

`PATCH /clientes/{id}/foto-perfil`

- **Request:** `multipart/form-data`, campo `arquivo` (imagem JPEG, PNG ou WEBP).
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`Selecione uma imagem válida.`, `Formato de imagem inválido. Envie JPEG, PNG ou WEBP.` ou usuário sem titularidade); `401 Unauthorized`; `404 Not Found` (cliente inexistente); `409 Conflict` (`Erro ao ler o conteúdo da imagem enviada.`); `502 Bad Gateway` (falha no provedor de armazenamento).

## Veículos

Formato de `VeiculoDTO`:
```json
{ "placa": "ABC1D23", "marca": "", "modelo": "", "cor": "", "categoria": "CARRO" }
```

`POST /clientes/{clienteId}/veiculos`

- **Request:** Path `clienteId` (UUID) e JSON:
  ```json
  { "placa": "ABC1D23", "marca": "", "modelo": "", "cor": "", "categoria": "CARRO" }
  ```
- **Response:**
  - **Sucesso:** `201 Created` (sem corpo).
  - **Erros:** `400 Bad Request` (campos inválidos ou `A operação só pode ser realizada pelo cliente autenticado.`); `401 Unauthorized`; `404 Not Found` (`Cliente não encontrado...` ou `Categoria de veículo não encontrada: ...`); `409 Conflict` (placa duplicada/violação de integridade).

`GET /clientes/{clienteId}/veiculos`

- **Request:** Path `clienteId` (UUID).
- **Response:**
  - **Sucesso:** `200 OK` — lista de `VeiculoDTO`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser realizada pelo cliente autenticado.`); `401 Unauthorized`; `404 Not Found` (`Cliente não encontrado com o id = ...`).

`GET /clientes/veiculos/placa/{placa}`

- **Request:** Path `placa` (placa do veículo).
- **Response:**
  - **Sucesso:** `200 OK` — `VeiculoDTO`.
  - **Erros:** `400 Bad Request` (`A placa informada é inválida.`); `401 Unauthorized`; `404 Not Found` (`Veículo não encontrado com a placa = ...` para o cliente autenticado).

`PUT /clientes/{clienteId}/veiculos/{veiculoId}`

- **Request:** Paths `clienteId` e `veiculoId` (UUIDs) e JSON:
  ```json
  {
    "placa": "ABC1D23",
    "marca": "",
    "modelo": "",
    "cor": "",
    "categoria": "CARRO"
  }
  ```
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (DTO inválido, `Veículo não pertence ao cliente autenticado.` ou usuário sem titularidade); `401 Unauthorized`; `404 Not Found` (veículo/categoria/cliente inexistente); `409 Conflict` (placa duplicada/violação de integridade).

`DELETE /clientes/{clienteId}/veiculos/{veiculoId}`

- **Request:** Paths `clienteId` e `veiculoId` (UUIDs).
- **Response:**
  - **Sucesso:** `204 No Content` (veículo marcado como inativo).
  - **Erros:** `400 Bad Request` (`Veículo não pertence ao cliente autenticado.` ou usuário sem titularidade); `401 Unauthorized`; `404 Not Found` (veículo ou cliente inexistente).

## Formato de erro

As respostas de erro com corpo usam `StandardError`:
```json
{ "timestamp": "2026-01-01T12:00:00Z", "status": 400, "error": "Bad Request", "message": "Descrição do erro", "path": "/clientes/..." }
```
