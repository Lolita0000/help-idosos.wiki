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

### Condição Inicial
Usuário autenticado no workspace "Cuidados da Vovó Rosa" com o painel de configuração do PDF aberto. O workspace possui registros no período de 01/04/2026 a 10/04/2026. O período de 01/03/2026 a 10/03/2026 não possui nenhum registro.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Período informado | "01/04/2026 a 10/04/2026" | (em branco) | "01/03/2026 a 10/03/2026" | "01/04/2026 a 10/04/2026" |
| Registros no período | Sim | Não se aplica | Não | Sim |
| Usuário membro do workspace | Sim | Sim | Sim | Não |
| PDF gerado | Sim | Não | Não | Não |
| Mensagem de erro | Não | Sim — campo período obrigatório | Sim — nenhum registro encontrado | Sim — HTTP 403 retornado |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Período "01/04/2026 a 10/04/2026" com registros e usuário membro | PDF gerado | A verificar | P |
| Regra 2 | Período em branco | Erro de campo obrigatório | A verificar | P |
| Regra 3 | Período "01/03/2026 a 10/03/2026" sem registros | Mensagem de ausência de dados | A verificar | P |
| Regra 4 | Usuário não membro tenta gerar PDF | HTTP 403 retornado | A verificar | P |