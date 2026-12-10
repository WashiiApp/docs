# CONTRATO - NOTIFICACAO_CONTROLLER

Lista as notificações destinadas ao cliente ou lava-jato e permite marcá-las como lidas. A configuração atual deixa essas rotas públicas; quando um token válido é enviado, o serviço confere titularidade e retorna `400 Bad Request` se o identificador não for do usuário. Um token Bearer inválido é rejeitado com `401 Unauthorized`.

## Consulta de notificações

`GET /notificacoes/cliente/{clienteId}`

- **Request:** Path `clienteId` (UUID). Query opcionais: `lida` (boolean), `page` (página, iniciando em 0) e `size` (itens por página). Sem `page` e `size`, retorna lista completa; se qualquer um deles for informado, retorna página. Páginas negativas são ajustadas para 0; tamanho padrão 20 e máximo 100 (valores menores que 1 usam o padrão).
- **Response:**
  - **Sucesso:** `200 OK` — lista de `NotificacaoResponse` ou página Spring de `NotificacaoResponse`, conforme a paginação:
  ```json
  [{ "id": "UUID", "agendamentoId": "UUID", "titulo": "", "mensagem": "", "data": "2026-12-10", "hora": "10:00:00", "lida": false, "tipoRemetente": "LAVA_JATO", "createdAt": "2026-12-10T10:00:00Z" }]
  ```
  - **Erros:** `400 Bad Request` (UUID/query inválidos ou `A operação só pode ser executada pelo usuário autenticado.` quando há token de outro usuário); `401 Unauthorized` (token Bearer inválido, se enviado); `500 Internal Server Error` (falha inesperada).

`GET /notificacoes/lava-jato/{lavaJatoId}`

- **Request:** Path `lavaJatoId` (UUID); mesmos parâmetros `lida`, `page` e `size` da rota de cliente.
- **Response:**
  - **Sucesso:** `200 OK` — lista ou página Spring de `NotificacaoResponse` (formato acima).
  - **Erros:** `400 Bad Request` (UUID/query inválidos ou `A operação só pode ser executada pelo usuário autenticado.` quando há token de outro usuário); `401 Unauthorized` (token Bearer inválido, se enviado); `500 Internal Server Error` (falha inesperada).

## Leitura

`PATCH /notificacoes/{id}/ler`

- **Request:** Path `id` (UUID da notificação); sem corpo.
- **Response:**
  - **Sucesso:** `200 OK` — `NotificacaoResponse` atualizado com `lida: true`.
  - **Erros:** `400 Bad Request` (UUID inválido ou `A notificação informada não pertence ao usuário autenticado.` quando há token de outro usuário); `401 Unauthorized` (token Bearer inválido, se enviado); `404 Not Found` (`Notificação não encontrada para o ID: ...`).
