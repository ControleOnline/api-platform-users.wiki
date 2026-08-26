# POST /users — ROLE_HUMAN e vínculo people (IRI)

Documentação técnica da operação de **criação de usuário** no backend `api-platform-users`, alinhada ao fluxo Client Details / UsersTab.

Página canônica do fluxo UI:  
[ui-customers — Client Details — criar usuário](https://github.com/ControleOnline/ui-customers/wiki/Client-Details-Criar-Usuario)

Trilha: [app-community#369](https://github.com/ControleOnline/app-community/issues/369).

## Objetivo

Registrar o contrato de segurança e payload esperado por `POST /users` quando a criação parte do detalhe de pessoa (MANAGER / CRM / etc.).

## Operação

| Item | Valor |
| --- | --- |
| Método / path | `POST /users` |
| Controller | `CreateUserAction` → `UserService::createUserFromContent` |
| Security | `securityPostDenormalize: is_granted('ROLE_HUMAN')` |
| Grupo de serialização (resposta) | `user:read` (via HydratorService) |

Demais operações relacionadas no mesmo recurso usam o mesmo papel humano:

- `DELETE /users/{id}` — `ROLE_HUMAN`
- `PUT .../change-api-key` e `.../change-password` — `ROLE_HUMAN`

## Payload esperado

O corpo deve incluir, entre outros:

- `username`, `password`
- **`people`**: IRI da pessoa, no formato `/people/{id}` (não id numérico isolado)
- `timezone` (opcional): IRI `/timezones/{id}`

A UI em `ui-customers` normaliza o vínculo com `toPeopleIri` antes do `createUser` do store.

## Autenticação

A requisição deve carregar credencial de sessão válida (header de token do app). Sem autenticação, o firewall/security nega a operação. O cliente trata 401 e a mensagem `Authentication required` com feedback orientando novo login.

## O que este módulo não faz

- Não implementa a UI de Client Details (responsabilidade de `ui-customers`).
- Não define o auto-cadastro público (trilha distinta em people / create-account).

## Links

| Destino | URL |
| --- | --- |
| Página canônica (UI) | https://github.com/ControleOnline/ui-customers/wiki/Client-Details-Criar-Usuario |
| Home deste módulo | https://github.com/ControleOnline/api-platform-users/wiki |
| App home | https://github.com/ControleOnline/app-community/wiki |
