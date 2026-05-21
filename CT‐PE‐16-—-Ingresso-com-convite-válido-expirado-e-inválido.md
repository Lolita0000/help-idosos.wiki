**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-16 |
| Título | Ingresso com convite válido, expirado e inválido |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T12 — Ingressar com convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Código de convite expirado aceito |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema aceita apenas códigos de convite válidos e dentro do prazo de 1 hora, rejeitando códigos expirados ou inexistentes.

### Partições de Equivalência

| Classe | Tipo | Código | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Válida — código existe no sistema e foi gerado há menos de 1 hora | Código válido e dentro do prazo de 1 hora | Ingresso realizado |
| Classe 2 | Inválida — código existe no sistema mas foi gerado há mais de 1 hora | Código expirado (mais de 1 hora) | Mensagem de expiração |
| Classe 3 | Inválida — código não existe na base de dados do sistema | Código inexistente | Mensagem de código inválido |

### Casos de Teste

| Caso | Código | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | Válido dentro do prazo de 1 hora | Ingresso realizado | A verificar | P |
| 2 | Expirado (mais de 1 hora) | Mensagem de expiração | A verificar | P |
| 3 | Inexistente | Mensagem de inválido | A verificar | P |