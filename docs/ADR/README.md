# Architecture Decision Records (ADRs)

ADRs documentam **por que** uma decisão foi tomada — contexto, alternativas
descartadas, trade-offs. Não devem ser inferidos do código; precisam ser
escritos por humanos no momento da decisão (ou logo após).

## Como adicionar um ADR

1. Copie o template abaixo para `docs/ADR/NNNN-titulo-curto.md` com o próximo
   número sequencial (zero-padded em 4 dígitos).
2. Marque como `proposed`, `accepted`, `deprecated` ou `superseded`.
3. Linke o ADR no `CLAUDE.md` (seção "Índice de documentação") se for relevante
   para o trabalho de agente.

## Template

```markdown
# NNNN. Título da decisão

- **Status**: proposed | accepted | deprecated | superseded by [ADR-XXXX]
- **Data**: YYYY-MM-DD
- **Autores**: @fulano, @ciclano

## Contexto

O que motivou esta decisão? Que problema estávamos enfrentando? Quais forças
estavam em jogo (técnicas, organizacionais, prazo)?

## Decisão

Qual foi a decisão tomada? Seja direto e específico.

## Consequências

- Positivas:
- Negativas / dívida assumida:
- Neutras / a observar:

## Alternativas consideradas

- Opção A — por que foi descartada.
- Opção B — por que foi descartada.

## Referências

- Issues, PRs, threads, posts ou docs externas que embasaram a decisão.
```

## ADRs existentes

_(nenhum até o momento)_
