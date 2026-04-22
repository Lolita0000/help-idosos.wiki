# Casos de Teste — Jair Ramos Santos

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-11 — Criacao de workspace com dados validos e invalidos

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-11 |
| Titulo | Criacao de workspace com dados validos e invalidos |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T1 — Criar workspace com dados validos |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema cria o workspace corretamente quando todos os campos sao preenchidos e bloqueia quando campos obrigatorios estao ausentes.

### Particoes de Equivalencia

| Classe | Tipo | Dados | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Valida | Nome e sujeito preenchidos | Workspace criado com sucesso |
| Classe 2 | Invalida | Nome preenchido sem sujeito | Sistema bloqueia e destaca campo |
| Classe 3 | Invalida | Sujeito preenchido sem nome | Sistema bloqueia e destaca campo |
| Classe 4 | Invalida | Todos os campos vazios | Todos os campos destacados |

### Casos de Teste

| Caso | Nome | Sujeito | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | Cuidados Sr Joao | Sr Joao | Workspace criado | Workspace criado | A |
| 2 | Cuidados Sr Joao | (vazio) | Campo sujeito destacado | Campo destacado | A |
| 3 | (vazio) | Sr Joao | Campo nome destacado | Campo destacado | A |
| 4 | (vazio) | (vazio) | Ambos os campos destacados | Campos destacados | A |

---

## CT-PE-12 — Exclusao logica e fisica de registros

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-12 |
| Titulo | Exclusao logica e fisica de registros |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF27 — Exclusao logica de registros |
| Requisito | R7 — HU-07 Excluir registro |
| Modo de Falha | F27 — Exclusao fisica em vez de logica |
| Responsavel | Jair Ramos Santos |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema realiza exclusao logica (soft-delete) em vez de exclusao fisica dos registros.

### Particoes de Equivalencia

| Classe | Tipo | Situacao | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Valida | Exclusao pelo autor | Status deleted no banco e sumo do historico |
| Classe 2 | Valida | Exclusao pelo admin | Status deleted no banco e registro no AuditLog |
| Classe 3 | Invalida | Exclusao fisica detectada | Registro removido fisicamente — falha |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|-------------------|------------------|--------|
| 1 | Autor exclui | Status deleted no banco | Status correto no banco | A |
| 2 | Admin exclui | Status deleted e AuditLog | Ambos corretos | A |
| 3 | Verificacao banco | Sem remocao fisica | Nenhum DELETE fisico encontrado | A |

---

## CT-AVB-11 — Tamanho do nome do workspace

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-11 |
| Titulo | Tamanho do nome do workspace |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T1 — Criar workspace com dados validos |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | C — Em construcao |

### Objetivo

Verificar o comportamento do sistema nos limites de tamanho do nome do workspace.

### Valores de Borda

| Limite | Tamanho | Resultado Esperado |
|--------|---------|-------------------|
| Abaixo do minimo | 0 caracteres | Campo obrigatorio |
| Minimo valido | 1 caractere | Workspace aceito |
| Maximo valido | 100 caracteres | Workspace aceito |
| Acima do maximo | 101 caracteres | Nome rejeitado |

### Casos de Teste

| Caso | Nome | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | (vazio) | 0 | Campo obrigatorio | A verificar | C |
| 2 | A | 1 | Workspace criado | A verificar | C |
| 3 | Nome com 100 chars | 100 | Workspace criado | A verificar | C |
| 4 | Nome com 101 chars | 101 | Nome rejeitado | A verificar | C |

---

## CT-AVB-12 — Prazo de validade do link de redefinicao de senha

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-12 |
| Titulo | Prazo de validade do link de redefinicao de senha |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF30 — Link de redefinicao de senha |
| Requisito | R10 — HU-10 Redefinir senha de membro |
| Modo de Falha | F30 — Link de redefinicao reutilizado |
| Responsavel | Jair Ramos Santos |
| Estado | C — Em construcao |

### Objetivo

Verificar se o link de redefinicao de senha expira corretamente apos 1 hora conforme especificado.

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Antes da expiracao | 59 minutos apos geracao | Link valido |
| No limite | 60 minutos exatos | Link invalido |
| Apos expiracao | 61 minutos | Link invalido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 59 min | Link aceito | A verificar | C |
| 2 | 60 min | Link expirado | A verificar | C |
| 3 | 61 min | Link expirado | A verificar | C |

---

## CT-TD-11 — Combinacoes de campos na criacao de workspace

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-11 |
| Titulo | Combinacoes de campos na criacao de workspace |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T2 — Criar workspace sem sujeito |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo

Verificar o comportamento do sistema para todas as combinacoes de preenchimento dos campos obrigatorios na criacao do workspace.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Nome do workspace preenchido | Sim | Sim | Nao | Nao |
| Nome do sujeito preenchido | Sim | Nao | Sim | Nao |
| Workspace criado | Sim | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos preenchidos | Workspace criado | A verificar | P |
| Regra 2 | Sem sujeito | Erro no campo sujeito | A verificar | P |
| Regra 3 | Sem nome | Erro no campo nome | A verificar | P |
| Regra 4 | Todos vazios | Erros em todos os campos | A verificar | P |

---

## CT-TD-12 — Combinacoes de papel na exclusao de conta LGPD

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-12 |
| Titulo | Combinacoes de papel na exclusao de conta LGPD |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T23 — Exclusao bloqueada para admin com membros |
| Requisito | R5 — HU-05 Solicitar exclusao de dados LGPD |
| Modo de Falha | F29 — Admin sem transferencia |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo

Verificar o comportamento do sistema para diferentes combinacoes de papel de usuario no fluxo de exclusao de conta.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario e administrador | Nao | Sim | Sim |
| Workspace tem membros ativos | Nao | Sim | Nao |
| Exclusao realizada | Sim | Nao | Sim |
| Aviso de transferencia exibido | Nao | Sim | Nao |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro comum solicita exclusao | Conta excluida | A verificar | P |
| Regra 2 | Admin com membros solicita exclusao | Aviso e bloqueio | A verificar | P |
| Regra 3 | Admin sem membros solicita exclusao | Conta excluida | A verificar | P |
