# Casos de Teste — Ana Luiza Rodrigues Machado

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-07 — Tempo de resposta dentro e fora do limite

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-07 |
| Titulo | Tempo de resposta dentro e fora do limite de 150ms |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF16 — Desempenho das operacoes principais |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F16 — Desempenho acima de 150ms |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo

Verificar se o sistema responde dentro do limite de 150ms para as operacoes principais.

### Particoes de Equivalencia

| Classe | Tipo | Tempo | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Valida | Ate 150ms | Operacao dentro do limite aceitavel |
| Classe 2 | Invalida | Entre 151ms e 500ms | Operacao fora do limite aceitavel |
| Classe 3 | Invalida | Acima de 500ms | Timeout ou degradacao critica |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 100ms | Dentro do limite | Dentro do limite | P |
| 2 | 200ms | Fora do limite | Fora do limite identificado | P |
| 3 | 600ms | Degradacao critica | Degradacao identificada | P |

---