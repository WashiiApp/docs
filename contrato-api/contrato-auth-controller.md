# CONTRATO - AUTH_CONTROLLER

Gerencia a autenticação, registro de novos perfis e o controle de sessão no sistema:

## **Cadastro e Autenticação:**

`POST /auth/register/cliente`

- **Request:**
  ```json
  {
    "email": "",
    "senha": "",
    "cidade": "",
    "estado": "",
    "cpf": "",
    "nome": "",
    "sobrenome": ""
  }
  ```
- **Response:** 
  - **Sucesso:** `201 Created`
  - **Erros:** `400 Bad Request` (e-mail inválido, senha fora de 8–72 caracteres, estado fora do padrão de duas letras, CPF diferente de 11 dígitos, demais campos obrigatórios inválidos ou `Os dados de cadastro foram rejeitados pelo provedor de autenticação.`); `409 Conflict` (`Já existe uma conta com os dados informados.` ou violação de integridade, como CPF já cadastrado); `502 Bad Gateway` (falha no provedor de autenticação); `500 Internal Server Error`.

`POST /auth/register/lava-jato`

- **Request:**
  ```json
  {
    "email": "",
    "senha": "",
    "cidade": "",
    "estado": "",
    "razaoSocial": "",
    "nomeFantasia": "",
    "fluxoSimultaneo": 1,
    "cnpj": "",
    "numero": "",
    "logradouro": "",
    "bairro": "",
    "cep": "",
    "coordenadas": {
      "latitude": 0.0,
      "longitude": 0.0
    }
  }
  ```
- **Response:** 
  - **Sucesso:** `201 Created`
  - **Erros:** `400 Bad Request` (e-mail inválido, senha fora de 8–72 caracteres, CNPJ ou CEP fora do formato, coordenadas fora dos limites, demais campos obrigatórios inválidos ou `Os dados de cadastro foram rejeitados pelo provedor de autenticação.`); `409 Conflict` (`Já existe uma conta com os dados informados.` ou violação de integridade, como CNPJ já cadastrado); `502 Bad Gateway` (falha no provedor de autenticação); `500 Internal Server Error`.

`POST /auth/login`

- **Request:** 
  ```json
  {
    "email": "",
    "senha": ""
  }
  ```
- **Response:** 
  - **Sucesso:** `200 OK`
  ```json
  {
    "access_token": "",
    "refresh_token": "",
    "expires_in": 0
  }
  ```
  - **Erros:** `400 Bad Request` (e-mail ausente/inválido ou senha ausente/com mais de 72 caracteres); `401 Unauthorized` (`E-mail ou senha inválidos.`); `502 Bad Gateway` (falha no provedor de autenticação); `500 Internal Server Error`.

## **Gestão de Sessão:**

`POST /auth/logout`

- **Request:** Header `Authorization: Bearer <token>`
- **Response:** 
  - **Sucesso:** `204 No Content`
  - **Erros:** `401 Unauthorized` (token Bearer inválido, se enviado); `502 Bad Gateway` (provedor de autenticação rejeitou a operação ou ficou indisponível); `500 Internal Server Error` (header `Authorization` ausente ou erro inesperado).

## Formato de erro

As respostas de erro com corpo usam `StandardError`:
```json
{ "timestamp": "2026-01-01T12:00:00Z", "status": 401, "error": "Unauthorized", "message": "Credenciais inválidas.", "path": "/auth/login" }
```
