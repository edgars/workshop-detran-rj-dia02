# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `movusr` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.

## 2. API

- [ ] 2.1 `GET /api/movusrs` paginado com busca; teste de paginação.
- [ ] 2.2 `POST /api/movusrs` validando o corpo (obrigatórios: nenhum); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/movusrs/:id`, `PUT /api/movusrs/:id`, `DELETE /api/movusrs/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/movusrs`: tabela com as colunas de lista (todos os campos), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/movusrs/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/movusrs/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-adc36283efcf`, `RK-5b5fd125041d`, `RK-d22cd4b848ec`, `RK-5507f17d8fd1` — IDUSR must reference an existing USUARIO; comentário `// RK-adc36283efcf` no ponto do código onde a regra vale.
- [ ] 4.2 Enforce `RK-25eec94c21e1`, `RK-75e7a427774d`, `RK-fbb2c97b506f`, `RK-e5734e864a38` — IDPROCESSO must reference an existing PROCESSO; comentário `// RK-25eec94c21e1` no ponto do código onde a regra vale.
- [ ] 4.3 Enforce `RK-18423f0f5e98`, `RK-b17a2ddfb67b` — Condition: Q1PUBLICADOWEB = 1; comentário `// RK-18423f0f5e98` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-18423f0f5e98`)
- [ ] 4.4 Enforce `RK-c454fdceb1a6` — Change: DBMemo1; comentário `// RK-c454fdceb1a6` no ponto do código onde a regra vale.
- [ ] 4.5 Enforce `RK-fb7eaa28c663` — Condition: qual = 'MOVUSR'; comentário `// RK-fb7eaa28c663` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-fb7eaa28c663`)
- [ ] 4.6 Enforce `RK-a68fb093d7b2` — Condition: (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA') or (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 7) = 'Entrada'); comentário `// RK-a68fb093d7b2` no ponto do código onde a regra vale.
- [ ] 4.7 Enforce `RK-81cef4af3709` — Condition: (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA'); comentário `// RK-81cef4af3709` no ponto do código onde a regra vale.
- [ ] 4.8 Enforce `RK-f515e68f33a7` — Condition: copy(Q1.fieldbyname('DESCRICAOMUDANCA').AsString, 1, 7) = 'Análise'; comentário `// RK-f515e68f33a7` no ponto do código onde a regra vale.

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/movusrs/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 006-movusrs --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
