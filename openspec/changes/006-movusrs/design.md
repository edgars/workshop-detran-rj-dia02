# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| descricaomudanca2 | Descricaomudanca2 | textarea | — | — | não | não |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-adc36283efcf`, `RK-5b5fd125041d`, `RK-d22cd4b848ec`, `RK-5507f17d8fd1`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-25eec94c21e1`, `RK-75e7a427774d`, `RK-fbb2c97b506f`, `RK-e5734e864a38`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-18423f0f5e98`, `RK-b17a2ddfb67b`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-c454fdceb1a6`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-fb7eaa28c663`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-a68fb093d7b2`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-81cef4af3709`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-f515e68f33a7`: a definir — ler a regra antes de escolher a camada

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-c454fdceb1a6` — origem (origem: `UMostraMovAnalise.pas:214`); condição legada: `Change handler on DBMemo1`
- `RK-a68fb093d7b2` — origem (origem: `UBM.pas:255`); condição legada: `(copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA') or (copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 7) = 'Entrada')`
- `RK-81cef4af3709` — origem (origem: `UBM.pas:267`); condição legada: `(copy(Q2.fieldbyname('DESCRICAOMUDANCA').asstring, 1, 5) = 'SAIDA')`
- `RK-f515e68f33a7` — origem (origem: `URelProdutividadePorAnalista.pas:94`); condição legada: `copy(Q1.fieldbyname('DESCRICAOMUDANCA').AsString, 1, 7) = 'Análise'`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.

## Open Questions

- **NEEDS REVIEW** `RK-18423f0f5e98`, `RK-b17a2ddfb67b` — Condition: Q1PUBLICADOWEB = 1
- **NEEDS REVIEW** `RK-fb7eaa28c663` — Condition: qual = 'MOVUSR'
