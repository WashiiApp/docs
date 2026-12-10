# CONTRATO - LAVA_JATO_CONTROLLER

Gerencia consulta de lava-jatos, expediente, serviços, avaliações, preços por categoria e horários disponíveis. A configuração atual deixa estas rotas públicas; quando a operação compara o usuário autenticado, a divergência retorna `400 Bad Request`. Um token Bearer inválido é rejeitado com `401 Unauthorized`.

## Cadastro e busca

`GET /lavajatos/{id}`

- **Request:** Path `id` (UUID).
- **Response:**
  - **Sucesso:** `200 OK` — `LavaJatoResponse`, contendo identificadores, dados cadastrais, endereço e coordenadas.
  - **Erros:** `400 Bad Request` (UUID inválido); `404 Not Found` (`Lava-jato não encontrado com o id = ...`); `500 Internal Server Error`.

`GET /lavajatos/proximos`

- **Request:** Query obrigatórias `latitude`, `longitude`; opcionais `raioKm` (padrão 10) e `limite` (padrão 20; permitido de 1 a 100).
- **Response:**
  - **Sucesso:** `200 OK` — lista de `{ "lavaJato": LavaJatoResponse, "distanciaMetros": 0.0 }`.
  - **Erros:** `400 Bad Request` (`Informe coordenadas válidas (latitude entre -90 e 90 e longitude entre -180 e 180).`, `O raio deve ser maior que zero e não pode ultrapassar 100 km.`, `O limite deve estar entre 1 e 100 estabelecimentos.` ou parâmetro ausente/inválido).

`PUT /lavajatos/{id}`

- **Request:** Path `id` (UUID) e JSON `AtualizacaoLavaJatoRequest`:
  ```json
  { "fotoPerfil": "", "razaoSocial": "", "nomeFantasia": "", "fluxoSimultaneo": 1, "cnpj": "", "cidade": "", "estado": "", "logradouro": "", "numero": "", "bairro": "", "cep": "", "telefone": "", "latitude": 0.0, "longitude": 0.0 }
  ```
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (`Lava-jato não encontrado com o id = ...`); `409 Conflict` (violação de integridade dos dados); `500 Internal Server Error` (falha inesperada).

`PATCH /lavajatos/{id}/foto-perfil`

- **Request:** `multipart/form-data`, campo `arquivo` (JPEG, PNG ou WEBP).
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`Selecione uma imagem válida.`, `Formato de imagem inválido. Envie JPEG, PNG ou WEBP.` ou usuário sem titularidade); `404 Not Found` (`Lava-jato não encontrado com o id = ...`); `409 Conflict` (`Erro ao ler o conteúdo da imagem enviada.`); `502 Bad Gateway` (falha no provedor de armazenamento).

`DELETE /lavajatos/{id}`

- **Request:** Path `id` (UUID).
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (`Lava-jato não encontrado com o id = ...`); `409 Conflict` (violação de integridade dos dados).

## Expediente

Objeto `ExpedienteRequest`: `{ "diaSemanaId": "UUID", "horarioInicio": "08:00:00", "horarioTermino": "18:00:00" }`.

`POST /lavajatos/{id}/expedientes`

- **Request:** Path `id` e lista JSON de `ExpedienteRequest`:
  ```json
  [{ "diaSemanaId": "UUID", "horarioInicio": "08:00:00", "horarioTermino": "18:00:00" }]
  ```
- **Response:**
  - **Sucesso:** `201 Created` — lista no formato `[ { "id": "UUID", "diaSemanaId": "UUID", "diaSemana": "Segunda-feira", "horarioInicio": "08:00:00", "horarioTermino": "18:00:00" } ]`.
  - **Erros:** `400 Bad Request` (dia ou horário ausente, `O horário de término deve ser posterior ao horário de início.` ou usuário sem titularidade); `404 Not Found` (`Lava-jato não encontrado...` ou `Dia da semana não encontrado com o id = ...`); `409 Conflict` (violação de integridade).

`GET /lavajatos/{id}/expedientes`

- **Request:** Path `id`.
- **Response:**
  - **Sucesso:** `200 OK` — lista de `ExpedienteResponse` (vazia se não houver expediente cadastrado).
  - **Erros:** `400 Bad Request` (UUID inválido); `404 Not Found` (`Lava-jato não encontrado com o id = ...`).

`PUT /lavajatos/{id}/expedientes`

- **Request:** Path `id` e lista JSON de `ExpedienteRequest`:
  ```json
  [{ "diaSemanaId": "UUID", "horarioInicio": "08:00:00", "horarioTermino": "18:00:00" }]
  ```
- **Response:**
  - **Sucesso:** `200 OK` — lista de `ExpedienteResponse`.
  - **Erros:** `400 Bad Request` (horários inválidos ou `A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (`Lava-jato não encontrado...` ou `Dia da semana não encontrado com o id = ...`); `409 Conflict` (violação de integridade).

`DELETE /lavajatos/{id}/expedientes/{expedienteId}`

- **Request:** Paths `id` e `expedienteId` (UUIDs).
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (`Expediente não encontrado para o estabelecimento informado.`).

## Serviços

`POST /lavajatos/{lavaJatoId}/servicos`

- **Request:** Path `lavaJatoId` e JSON:
  ```json
  { "categoriaServicoId": "UUID", "nome": "", "descricao": "" }
  ```
- **Response:**
  - **Sucesso:** `201 Created` (sem corpo).
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.` ou campos obrigatórios inválidos); `404 Not Found` (`Lava Jato não encontrado com o id = ...` ou `Categoria de serviço não encontrada com o id = ...`); `409 Conflict` (violação de integridade).

`GET /lavajatos/{lavaJatoId}/servicos`

- **Request:** Path `lavaJatoId` (UUID).
- **Response:**
  - **Sucesso:** `200 OK` — lista de `ServicoResponse` (`id`, `nome`, `descricao`, `ativo`, `categoriaServico` e `custom`).
  - **Erros:** `400 Bad Request` (UUID inválido); `404 Not Found` (`Lava Jato não encontrado com o id = ...`). Se o lava-jato existe e não tem serviços, o retorno é uma lista vazia.

`GET /lavajatos/{lavaJatoId}/servicos/{servicoId}`

- **Request:** Paths `lavaJatoId` e `servicoId` (UUIDs).
- **Response:**
  - **Sucesso:** `200 OK` — `ServicoResponse`.
  - **Erros:** `400 Bad Request` (UUID inválido); `404 Not Found` (`Lava Jato não encontrado com o id = ...`, `Serviço não encontrado com o id = ...` ou `Serviço não encontrado para o lava-jato informado.`).

`PUT /lavajatos/{lavaJatoId}/servicos/{servicoId}`

- **Request:** Paths `lavaJatoId` e `servicoId` e JSON:
  ```json
  { "categoriaServicoId": "UUID", "nome": "", "descricao": "" }
  ```
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (categoria/nome/descrição inválidos ou `A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (lava-jato, serviço ou categoria inexistente); `409 Conflict` (nome de serviço já usado no mesmo lava-jato ou outra violação de integridade).

`DELETE /lavajatos/{lavaJatoId}/servicos/{servicoId}`

- **Request:** Paths `lavaJatoId` e `servicoId` (UUIDs).
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (lava-jato/serviço inexistente ou serviço não vinculado ao lava-jato).

`PATCH /lavajatos/{lavaJatoId}/servicos/{servicoId}/status`

- **Request:** Paths `lavaJatoId` e `servicoId` e JSON:
  ```json
  {
    "ativo": true
  }
  ```
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.` ou `O serviço não foi encontrado para o lava-jato informado.`); `401 Unauthorized` (token Bearer inválido); `500 Internal Server Error` se o token estiver ausente, pois esta rota acessa a identidade autenticada sem verificação nula.

## Avaliações

`GET /lavajatos/{lavaJatoId}/servicos/{servicoId}/avaliacoes`

- **Request:** Paths `lavaJatoId` e `servicoId`.
- **Response:**
  - **Sucesso:** `200 OK` — lista de `{ "id": "UUID", "clienteId": "UUID", "servicoId": "UUID", "data": "2026-12-10", "nivelSatisfacao": 5, "comentario": "" }`.
  - **Erros:** `400 Bad Request` (UUID inválido); `404 Not Found` (`Lava Jato não encontrado com o id = ...` ou `Serviço não encontrado para o lava-jato informado.`).

`POST /lavajatos/{lavaJatoId}/servicos/{servicoId}/avaliacoes`

- **Request:** Paths `lavaJatoId` e `servicoId` e JSON:
  ```json
  { "clienteId": "UUID", "nivelSatisfacao": 5, "comentario": "" }
  ```
  Se um token for enviado, o ID do usuário autenticado prevalece sobre `clienteId`. Sem token, `clienteId` deve ser informado.
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (nota ausente/fora de 1–5; sem token e sem `clienteId`, `O cliente autenticado é obrigatório para avaliar o serviço.`; ou `Não é possível um cliente avaliar um serviço o qual ainda não tenha usado`); `404 Not Found` (lava-jato, serviço ou cliente inexistente); `409 Conflict` (cliente já avaliou esse serviço ou outra violação de integridade).

`DELETE /lavajatos/{lavaJatoId}/servicos/{servicoId}/avaliacoes/{avaliacaoId}`

- **Request:** Paths `lavaJatoId`, `servicoId` e `avaliacaoId` (UUIDs).
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A avaliação informada não pertence ao usuário autenticado.`); `404 Not Found` (lava-jato/serviço inexistente, `Avaliação não encontrada com o id = ...` ou `Avaliação não encontrada para o serviço informado.`).

## Preços por categoria

`GET /lavajatos/{lavaJatoId}/servicos/{servicoId}/precos`

- **Request:** Paths `lavaJatoId` e `servicoId`.
- **Response:**
  - **Sucesso:** `200 OK` — lista de `{ "id": "UUID", "duracao": "00:30:00", "preco": 0.00, "categoriaVeiculo": { "id": "UUID", "nome": "CARRO" } }`.
  - **Erros:** `400 Bad Request` (UUID inválido); `404 Not Found` (lava-jato ou serviço não encontrado para o lava-jato).

`POST /lavajatos/{lavaJatoId}/servicos/{servicoId}/precos`

- **Request:** Paths `lavaJatoId` e `servicoId` e lista JSON:
  ```json
  [{ "categoriaVeiculoId": "UUID", "duracao": "00:30:00", "preco": 0.00 }]
  ```
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (lava-jato, serviço ou `Categoria de veiculo não encontrada com o id = ...`); `409 Conflict` (violação de integridade).

`PUT /lavajatos/{lavaJatoId}/servicos/{servicoId}/precos/{precoId}`

- **Request:** Paths `lavaJatoId`, `servicoId` e `precoId` e JSON:
  ```json
  { "categoriaVeiculoId": "UUID", "duracao": "00:30:00", "preco": 0.00 }
  ```
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (serviço, categoria de veículo ou customização de preço inexistente/não vinculada ao serviço).

`DELETE /lavajatos/{lavaJatoId}/servicos/{servicoId}/precos/{precoId}`

- **Request:** Paths `lavaJatoId`, `servicoId` e `precoId`.
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`A operação só pode ser executada pelo lava-jato autenticado.`); `404 Not Found` (serviço ou customização de preço inexistente/não vinculada ao serviço).

## Horários disponíveis

`GET /lavajatos/{id}/horarios-disponiveis`

- **Request:** Path `id`; query `servicoIds` (um ou mais UUIDs), `categoriaVeiculoId` (UUID), `data` (`LocalDate`, opcional; quando omitida, usa a data atual).
- **Response:**
  - **Sucesso:** `200 OK` — `{ "lavaJatoId": "UUID", "data": "2026-12-10", "duracaoTotalMinutos": 60, "horariosDisponiveis": ["09:00:00"] }`.
  - **Erros:** `400 Bad Request` (parâmetro obrigatório ausente/inválido, `A data consultada não pode estar no passado.`, `Informe pelo menos um serviço.`, `Não informe serviços duplicados.`, serviços de outro lava-jato, serviço sem preço para a categoria ou duração total inválida); `404 Not Found` (lava-jato, categoria ou serviço inexistente/inativo).

## Formato de erro

```json
{ "timestamp": "2026-01-01T12:00:00Z", "status": 400, "error": "Bad Request", "message": "Descrição do erro", "path": "/lavajatos/..." }
```
