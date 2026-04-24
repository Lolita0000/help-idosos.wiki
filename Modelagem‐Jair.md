# Casos de Teste - Jair Ramos Santos

**Projeto:** Elo de Cuidado | **Grupo:** 10 - UCB 2026

---

## CT-PE-11 - Criação de workspace com dados válidos e inválidos

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-11 |
| Título | Criação de workspace com dados válidos e inválidos |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T1 - Criar workspace com dados válidos |
| Requisito | R1 - HU-01 Criar workspace |
| Modo de Falha | F26 - Workspace sem sujeito acompanhado |
| Responsável | Jair Ramos Santos |
| Estado | P - Pendente |

### Objetivo

Verificar se o sistema cria o workspace corretamente quando todos os campos são preenchidos e bloqueia quando campos obrigatórios estão ausentes.

### Partições de Equivalência

| Classe | Tipo | Dados | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Valida | Nome e sujeito preenchidos | Workspace criado com sucesso |
| Classe 2 | Invalida | Nome preenchido sem sujeito | Sistema bloqueia e destaca campo |
| Classe 3 | Invalida | Sujeito preenchido sem nome | Sistema bloqueia e destaca campo |
| Classe 4 | Invalida | Todos os campos vazios | Todos os campos destacados |

### Casos de Teste

| Caso | Nome | Sujeito | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | Cuidados Sr João | Sr Joao | Workspace criado | Workspace criado | P |
| 2 | Cuidados Sr João | (vazio) | Campo sujeito destacado | Campo destacado | P |
| 3 | (vazio) | Sr João | Campo nome destacado | Campo destacado | P |
| 4 | (vazio) | (vazio) | Ambos os campos destacados | Campos destacados | P |

---

## CT-PE-12 - Exclusão lógica e física de registros

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-12 |
| Título | Exclusão lógica e física de registros |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Controle de Falha |
| Referência | TF27 - Exclusão lógica de registros |
| Requisito | R7 - HU-07 Excluir registro |
| Modo de Falha | F27 - Exclusão física em vez de lógica |
| Responsavel | Jair Ramos Santos |
| Estado | P - Pendente |

### Objetivo

Verificar se o sistema realiza exclusão lógica (i.e. soft-delete) em vez de exclusão física dos registros.

### Partições de Equivalência

| Classe | Tipo | Situação | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Valida | Exclusão pelo autor | Status `deleted` no banco e sumo do histórico |
| Classe 2 | Valida | Exclusão pelo admin | Status `deleted` no banco e registro no AuditLog |
| Classe 3 | Invalida | Exclusão fisica detectada | Registro removido físicamente: falha |

### Casos de Teste

| Caso | Situação | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|-------------------|------------------|--------|
| 1 | Autor exclui | Status `deleted` no banco | Status correto no banco | P |
| 2 | Admin exclui | Status `deleted` e AuditLog | Ambos corretos | P |
| 3 | Verificação banco | Sem remoção física | Nenhum `DELETE` físico encontrado | P |

---

## CT-AVB-11 - Tamanho do nome do workspace

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-11 |
| Título | Tamanho do nome do workspace |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Aceite |
| Refêrencia | T1 - Criar workspace com dados válidos |
| Requisito | R1 - HU-01 Criar workspace |
| Modo de Falha | F26 - Workspace sem sujeito acompanhado |
| Responsável | Jair Ramos Santos |
| Estado | P - Pendente |

### Objetivo

Verificar o comportamento do sistema nos limites de tamanho do nome do workspace.

### Valores de Borda

| Limite | Tamanho | Resultado Esperado |
|--------|---------|-------------------|
| Abaixo do mínimo | 0 caracteres | Campo obrigatório |
| Mínimo válido | 1 caractere | Workspace aceito |
| Maximo válido | 100 caracteres | Workspace aceito |
| Acima do máximo | 101 caracteres | Nome rejeitado |

### Casos de Teste

| Caso | Nome | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | (vazio) | 0 | Campo obrigatório | A verificar | P |
| 2 | P | 1 | Workspace criado | A verificar | P |
| 3 | Nome com 100 chars | 100 | Workspace criado | A verificar | P |
| 4 | Nome com 101 chars | 101 | Nome rejeitado | A verificar | P |

---

## CT-AVB-12 - Prazo de validade do link de redefinição de senha

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-12 |
| Título | Prazo de validade do link de redefinição de senha |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF30 - Link de redefinição de senha |
| Requisito | R10 - HU-10 Redefinir senha de membro |
| Modo de Falha | F30 - Link de redefinição reutilizado |
| Responsavel | Jair Ramos Santos |
| Estado | P - Pendente |

### Objetivo

Verificar se o link de redefinição de senha expira corretamente após 1 hora conforme especificado.

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Antes da expiração | 59 minutos e 59 segundos após geração | Link válido |
| No limite | 60 minutos exatos | Link inválido |
| Após expiração | 61 minutos | Link inválido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 59 min | Link aceito | A verificar | P |
| 2 | 60 min | Link expirado | A verificar | P |
| 3 | 61 min | Link expirado | A verificar | P |

---

## CT-TD-11 - Combinações de campos na criação de workspace

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-11 |
| Titulo | Combinações de campos na criação de workspace |
| Tecnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referencia | T2 - Criar workspace sem sujeito |
| Requisito | R1 - HU-01 Criar workspace |
| Modo de Falha | F26 - Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | P - Pendente |

### Objetivo

Verificar o comportamento do sistema para todas as combinações de preenchimento dos campos obrigatórios na criação do workspace.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Nome do workspace preenchido | Sim | Sim | Não | Não |
| Nome do sujeito preenchido | Sim | Não | Sim | Não |
| Workspace criado | Sim | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos preenchidos | Workspace criado | A verificar | P |
| Regra 2 | Sem sujeito | Erro no campo sujeito | A verificar | P |
| Regra 3 | Sem nome | Erro no campo nome | A verificar | P |
| Regra 4 | Todos vazios | Erros em todos os campos | A verificar | P |

---

## CT-TD-12 - Combinações de papel na exclusão de conta LGPD

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-12 |
| Titulo | Combinaçães de papel na exclusão de conta LGPD |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T23 - Exclusão bloqueada para admin com membros |
| Requisito | R5 - HU-05 Solicitar exclusão de dados LGPD |
| Modo de Falha | F29 - Admin sem transferência |
| Responsavál | Jair Ramos Santos |
| Estado | P - Pendente |

### Objetivo

Verificar o comportamento do sistema para diferentes combinações de papel de usuário no fluxo de exclusão de conta.

### Tabela de Decisão

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário e administrador | Não | Sim | Sim |
| Workspace tem membros ativos | Não | Sim | Não |
| Exclusão realizada | Sim | Não | Sim |
| Aviso de transferência exibido | Não | Sim | Não |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro comum solicita exclusão | Conta excluída | A verificar | P |
| Regra 2 | Admin com membros solicita exclusão | Aviso e bloqueio | A verificar | P |
| Regra 3 | Admin sem membros solicita exclusão | Conta excluída | A verificar | P |
