**Responsável:** Anna Julia Curcio Marques

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-06 |
| Título | Combinações de filtros na geração de PDF |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T43 - PDF disponibilizado para download |
| Requisito | R9 - HU-09 Gerar PDF |
| Modo de Falha | F11 - PDF com dados de workspace errado |
| Responsável | Anna Julia Curcio Marques |
| Estado | P - Pendente |

### Objetivo
Verificar o comportamento do sistema para todas as combinações de filtros e condições na geração do relatório PDF.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Período preenchido | Sim | Não | Sim | Sim |
| Registros no período | Sim | Sim | Não | Sim |
| Usuário membro do workspace | Sim | Sim | Sim | Não |
| PDF gerado | Sim | Não | Não | Não |
| Mensagem de erro | Não | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os filtros válidos e com registros | PDF gerado | A verificar | P |
| Regra 2 | Período não preenchido | Erro de campo obrigatório | A verificar | P |
| Regra 3 | Período sem registros | Mensagem de ausência de dados | A verificar | P |
| Regra 4 | Usuário não membro | HTTP 403 retornado | A verificar | P |