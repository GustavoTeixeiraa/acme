# Modelo de dados

Estrutura das tabelas do Acme. A fonte das decisões a respeito do produto é a
especificação; este documento registra como essas decisões se traduzem em tabelas.

## Relações

```
users ──< sessions
  │
  └──< customers ──< invoices
```

Todas as relações são de um para muitos. A chave estrangeira fica na tabela do
lado do muitos.

| Relação | Cardinalidade |
|---|---|
| Usuário e sessão | Um usuário mantém zero ou mais sessões |
| Usuário e cliente | Um usuário detém zero ou mais clientes |
| Cliente e fatura | Um cliente possui zero ou mais faturas |

## users

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `SERIAL` | Chave primária | Identificador |
| `name` | `TEXT` | `NOT NULL` | Nome apresentado na interface |
| `email` | `TEXT` | `NOT NULL`, `UNIQUE` | Credencial de acesso |
| `password_hash` | `TEXT` | `NOT NULL` | Sal e resultado da derivação da senha |
| `role` | `TEXT` | `NOT NULL`, padrão `user` | Papel do usuário |
| `created_at` | `TIMESTAMP` | `NOT NULL`, padrão instante corrente | Momento do cadastro |

A coluna `role` admite `user` e `admin`.

A coluna `password_hash` não guarda a senha.

## sessions

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `TEXT` | Chave primária | Identificador gerado aleatoriamente |
| `user_id` | `INTEGER` | `NOT NULL`, referencia `users(id)` | Usuário titular |
| `expires_at` | `TIMESTAMP` | `NOT NULL` | Instante de expiração |
| `created_at` | `TIMESTAMP` | `NOT NULL`, padrão instante corrente | Momento da criação |

O identificador não deriva de dado do usuário e não carrega informação.

A remoção de um usuário remove suas sessões em cascata.

## customers

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `SERIAL` | Chave primária | Identificador |
| `user_id` | `INTEGER` | `NOT NULL`, referencia `users(id)` | Usuário detentor |
| `name` | `TEXT` | `NOT NULL` | Nome do cliente |
| `email` | `TEXT` | `NOT NULL`, `UNIQUE` | Endereço de correio eletrônico |
| `image_url` | `TEXT` | — | Endereço da imagem de identificação |
| `created_at` | `TIMESTAMP` | `NOT NULL`, padrão instante corrente | Momento do cadastro |
