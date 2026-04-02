# Especificações (SPEC): API Auth

## Invariantes (Regras de Negócio Invioláveis)
1. Endpoints sob `v1` para domínios de Feature (Daily Log, Planning, BIM, Costs) regeitam qualquer Request sem Bearer JWT em cabeçalho.

## Contratos / Endpoints
### `POST /api/v1/auth/login`
Recebe as credenciais, retorna `{ token, userType }`

```gherkin
Cenário: Login Inválido
  Dado que um usuário insere credenciais erradas
  Então deve retornar 401 Unauthorized e NÃO retornar nenhum detalhe sobre a causa da falha por segurança.
```
