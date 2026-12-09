# Spec Delta

## Purpose

Cadastro de Movusrs: a aplicação SHALL manter os registros de `movusr` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Movusrs
O sistema SHALL exibir em `/movusrs` uma lista paginada de Movusrs com busca e as colunas: todos os campos.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/movusrs`
- **THEN** vê a tabela com as colunas todos os campos, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Movusrs
O sistema SHALL permitir criar um registro de Movusrs em `/movusrs/new` com os campos, nesta ordem: `descricaomudanca2`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `movusr` e a lista o exibe

### Requirement: Editar Movusrs
O sistema SHALL permitir editar um registro existente de Movusrs em `/movusrs/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Movusrs
O sistema SHALL permitir excluir um registro de Movusrs após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `movusr` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: IDUSR deve existir em USUARIO
O sistema SHALL aplicar as regras `RK-adc36283efcf`, `RK-5b5fd125041d`, `RK-d22cd4b848ec`, `RK-5507f17d8fd1`: IDUSR must reference an existing USUARIO (origem: schema, `MOVUSR.IDUSR`)

#### Scenario: Regra aplicada
- **WHEN** o operador salva com `IDUSR` que não aponta para um USUARIO existente
- **THEN** o formulário marca o campo, a API responde `400` e nada é gravado

### Requirement: IDPROCESSO deve existir em PROCESSO
O sistema SHALL aplicar as regras `RK-25eec94c21e1`, `RK-75e7a427774d`, `RK-fbb2c97b506f`, `RK-e5734e864a38`: IDPROCESSO must reference an existing PROCESSO (origem: schema, `MOVUSR.IDPROCESSO`)

#### Scenario: Regra aplicada
- **WHEN** o operador salva com `IDPROCESSO` que não aponta para um PROCESSO existente
- **THEN** o formulário marca o campo, a API responde `400` e nada é gravado

### Requirement: Condition: Q1PUBLICADOWEB = 1
O sistema SHALL aplicar as regras `RK-18423f0f5e98`, `RK-b17a2ddfb67b`: Condition: Q1PUBLICADOWEB = 1 (origem: `UMostraMovAnalise.pas:110`)

#### Scenario: Regra aplicada
- **WHEN** `Q1PUBLICADOWEB` igual a `1`
- **THEN** o sistema responde com "Condition: Q1PUBLICADOWEB = 1"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Change: DBMemo1
O sistema SHALL aplicar a regra `RK-c454fdceb1a6`: Change: DBMemo1 (origem: `UMostraMovAnalise.pas:214`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `DESCRICAOMUDANCA2`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: DBMemo1

### Requirement: Condition: qual = 'MOVUSR'
O sistema SHALL aplicar a regra `RK-fb7eaa28c663`: Condition: qual = 'MOVUSR' (origem: `UAnalise.pas:356`)

#### Scenario: Regra aplicada
- **WHEN** `qual` igual a "MOVUSR"
- **THEN** o sistema responde com "Condition: qual = 'MOVUSR'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA')…
O sistema SHALL aplicar a regra `RK-a68fb093d7b2`: Condition: (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA') or (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 7) = 'Entrada') (origem: `UBM.pas:255`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `DESCRICAOMUDANCA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA') or (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 7) = 'Entrada')

### Requirement: Condition: (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA')
O sistema SHALL aplicar a regra `RK-81cef4af3709`: Condition: (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA') (origem: `UBM.pas:267`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `DESCRICAOMUDANCA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA')

### Requirement: Condition: copy(Q1.fieldbyname('DESCRICAOMUDANCA').AsString, 1, 7) = 'Análise'
O sistema SHALL aplicar a regra `RK-f515e68f33a7`: Condition: copy(Q1.fieldbyname('DESCRICAOMUDANCA').AsString, 1, 7) = 'Análise' (origem: `URelProdutividadePorAnalista.pas:94`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `DESCRICAOMUDANCA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: copy(Q1.fieldbyname('DESCRICAOMUDANCA').AsString, 1, 7) = 'Análise'

