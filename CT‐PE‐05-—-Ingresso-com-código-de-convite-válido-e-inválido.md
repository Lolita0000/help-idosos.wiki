**Responsável:** Anna Julia Curcio Marques

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-05 |
| Título | Ingresso com código de convite válido e inválido |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T11 — Ingressar com convite válido |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Código de convite expirado aceito |
| Responsável | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema aceita apenas códigos de convite válidos e dentro do prazo, rejeitando códigos expirados ou inexistentes.

### Partições de Equivalência

| Classe | Tipo | Código | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Válida — código existe no sistema e está dentro do prazo de 24 horas | Código válido dentro do prazo | Usuário adicionado ao workspace |
| Classe 2 | Inválida — código existe no sistema mas ultrapassou o prazo de 24 horas | Código expirado | Mensagem de código expirado |
| Classe 3 | Inválida — código não existe na base de dados do sistema | Código inexistente | Mensagem de código inválido |
| Classe 4 | Inválida — campo de código não preenchido | Campo em branco | Mensagem de campo obrigatório |

### Casos de Teste

| Caso | Código | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | ELC-38XZ (válido) | Ingresso realizado | Ingresso realizado | P |
| 2 | Código expirado | Mensagem de expiração | Mensagem exibida | P |
| 3 | ZZZ-9999 (inválido) | Mensagem de código inválido | Mensagem exibida | P |
| 4 | (em branco) | Campo obrigatório | Mensagem exibida | P |