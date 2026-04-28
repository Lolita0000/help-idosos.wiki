**Responsável:** Anna Julia Curcio Marques

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-06 |
| Titulo | Geracao de PDF com e sem registros |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T41 — Gerar PDF com registros disponiveis |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F13 — PDF gerado sem registros |
| Responsavel | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema gera o PDF corretamente quando ha registros e exibe mensagem adequada quando nao ha.

### Particoes de Equivalencia

| Classe | Tipo | Situacao | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Valida | Workspace com registros no periodo | PDF gerado e disponibilizado |
| Classe 2 | Invalida | Workspace sem registros | Mensagem de ausencia de dados |
| Classe 3 | Invalida | Periodo sem registros | Mensagem de ausencia de dados |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Com registros no periodo | PDF gerado | PDF gerado e baixado | P |
| 2 | Sem registros | Mensagem de ausencia | Mensagem exibida | P |
| 3 | Periodo sem registros | Mensagem de ausencia | Mensagem exibida | P |