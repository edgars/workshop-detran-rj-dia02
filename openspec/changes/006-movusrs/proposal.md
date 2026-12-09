# Gestão de Movusrs

## Why

O sistema legado mantém Movusrs na tela "Movusrs" sobre a tabela `movusr` (1 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/movusrs`, `/movusrs/new`, `/movusrs/[id]/edit` e API `/api/movusrs`.
- 8 requirement(s) de negócio do legado, 2 marcado(s) **NEEDS REVIEW**.
- 0 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `movusrs`: cadastro de Movusrs: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `movusr` (migração própria).
- API `/api/movusrs` e páginas de lista/formulário.
- Depende da change de fundação.
