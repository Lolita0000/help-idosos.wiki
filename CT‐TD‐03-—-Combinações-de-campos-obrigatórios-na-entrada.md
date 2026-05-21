**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-03 |
| Título | Combinações de campos obrigatórios na entrada do diário |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T17 - Registrar entrada sem campos obrigatórios |
| Requisito | R4 - HU-04 Registrar entrada no diário |
| Modo de Falha | F40 - Entrada com campos em branco |
| Responsável | Gabriel Eduardo Barbosa da Silva |
| Estado | P - Pendente |

### Objetivo
Verificar o comportamento do sistema para todas as combinações de preenchimento dos campos obrigatórios na criação de uma entrada no diário.

### Condição Inicial
Usuário autenticado e membro do workspace "Cuidados da Vovó Rosa", com o modal de nova entrada aberto e todos os campos em branco.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Título | "Administração de insulina" | (em branco) | "Administração de insulina" | (em branco) |
| Descrição | "Aplicado 10 UI de insulina às 08h00" | "Aplicado 10 UI de insulina às 08h00" | (em branco) | (em branco) |
| Categoria | "Medicação" | "Medicação" | "Medicação" | (em branco) |
| Entrada salva | Sim | Não | Não | Não |
| Mensagem de erro | Não | Sim — campo título obrigatório | Sim — campo descrição obrigatório | Sim — todos os campos obrigatórios |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos preenchidos | Entrada salva com sucesso | A verificar | P |
| Regra 2 | Título em branco | Erro no campo título | A verificar | P |
| Regra 3 | Descrição em branco | Erro no campo descrição | A verificar | P |
| Regra 4 | Todos em branco | Erros em todos os campos | A verificar | P |