# CONTRATO - AGENDAMENTO_CONTROLLER

Gerencia criação, consulta, cancelamento, atualização de status e filtros dos agendamentos. Todas as rotas exigem `Authorization: Bearer <token>` e usam o usuário autenticado como identidade.

## Criação e consulta

`POST /agendamentos`

- **Request:** JSON `AgendamentoRequest`:
  ```json
  { "lavaJatoId": "UUID", "veiculoId": "UUID", "data": "2026-12-31", "hora": "14:30:00", "servicoIds": ["UUID"] }
  ```
- **Response:**
  - **Sucesso:** `201 Created` — `AgendamentoCriadoResponse`:
  ```json
  { "id": "UUID", "veiculoId": "UUID", "data": "2026-12-31", "hora": "14:30:00", "precoTotal": 0.00, "duracaoTotal": "01:00:00", "status": "AGENDADO" }
  ```
  - **Erros:** `400 Bad Request` (campos obrigatórios ausentes, `O veículo informado não pertence ao cliente autenticado.`, `A data e hora do agendamento devem ser futuras.`, `Informe pelo menos um serviço.`, `Não é permitido informar serviços duplicados.`, serviço inativo, sem lava-jato associado, pertencente a outro lava-jato ou sem preço para a categoria do veículo, ou `A duração total calculada para o agendamento é inválida.`); `401 Unauthorized`; `404 Not Found` (cliente, lava-jato, veículo ou serviço inexistente); `409 Conflict` (`O horário solicitado não está disponível ou excede a capacidade do estabelecimento.` ou violação de integridade dos dados).

`GET /agendamentos/{agendamentoId}`

- **Request:** Path `agendamentoId` (UUID).
- **Response:**
  - **Sucesso:** `200 OK` — `AgendamentoCriadoResponse` (formato acima).
  - **Erros:** `400 Bad Request` (`O agendamento informado não pertence ao usuário autenticado.`); `401 Unauthorized`; `404 Not Found` (`Agendamento não encontrado.`).

`GET /agendamentos`

- **Request:** Query opcionais `placaVeiculo`, `status` (`AGENDADO`, `CANCELADO` ou `CONCLUIDO`), `dataInicio` e `dataFim` (`LocalDateTime` ISO-8601), `categoriaVeiculoId` (UUID), e paginação (`page`, `size`; padrão página 0 com 20 itens, tamanho máximo 100). Os resultados são ordenados por data, hora e ID em ordem crescente. Exemplo: `/agendamentos?status=AGENDADO&page=0&size=20`.
- **Response:**
  - **Sucesso:** `200 OK` — página Spring de `AgendamentoCriadoResponse` (`content`, `pageable`, `totalElements`, `totalPages`, entre outros metadados).
  - **Erros:** `400 Bad Request` (filtros inválidos, status fora de `AGENDADO`, `CANCELADO` e `CONCLUIDO`, ou `A data inicial não pode ser posterior à data final.`); `401 Unauthorized`.

## Alteração de estado

`PATCH /agendamentos/{agendamentoId}/cancelar`

- **Request:** Path `agendamentoId` (UUID); sem corpo.
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (`O agendamento não pertence ao cliente autenticado.`); `401 Unauthorized`; `404 Not Found` (`Agendamento não encontrado.`); `409 Conflict` (`Agendamentos concluídos não podem ser cancelados.`, `Somente agendamentos ainda agendados podem ser cancelados pelo cliente.` ou `O agendamento não possui um lava-jato associado.`).

`PATCH /agendamentos/{agendamentoId}/status`

- **Request:** Path `agendamentoId` (UUID) e JSON:
  ```json
  { "status": "CONCLUIDO" }
  ```
  Valores aceitos: `AGENDADO`, `CANCELADO` e `CONCLUIDO`.
- **Response:**
  - **Sucesso:** `204 No Content`.
  - **Erros:** `400 Bad Request` (status ausente, `O agendamento não pertence ao lava-jato autenticado.` ou `O status AGENDADO é atribuído somente na criação.`); `401 Unauthorized`; `404 Not Found` (`Agendamento não encontrado.`); `409 Conflict` (`Transição de status não permitida.` ou conflito concorrente).

## Formato de erro

```json
{ "timestamp": "2026-01-01T12:00:00Z", "status": 400, "error": "Bad Request", "message": "Descrição do erro", "path": "/agendamentos/..." }
```
