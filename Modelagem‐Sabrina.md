# Casos de Teste — Maria Sabrina Pinho dos Santos

---

## CT-PE-17 — Geracao de PDF com usuario autorizado e nao autorizado

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-17 |
| Titulo | Geracao de PDF com usuario autorizado e nao autorizado |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF11 — PDF com dados do workspace correto |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F11 — PDF com dados de workspace errado |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Membro do workspace | PDF gerado com dados corretos |
| Classe 2 | Invalida | Nao membro | HTTP 403 retornado |
| Classe 3 | Invalida | Membro de outro workspace | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro ativo | PDF gerado | PDF gerado corretamente | A |
| 2 | Nao membro | HTTP 403 | HTTP 403 retornado | A |
| 3 | Membro de outro workspace | HTTP 403 | HTTP 403 retornado | A |

---

## CT-PE-18 — PDF com registros ativos e registros deletados

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-18 |
| Titulo | PDF com registros ativos e registros deletados |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T45 — PDF nao inclui registros excluidos |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F42 — PDF com registros deletados |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Registros | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Valida | Apenas registros ativos | PDF com todos os registros ativos |
| Classe 2 | Valida | Mix de ativos e deletados | PDF apenas com ativos |
| Classe 3 | Invalida | Apenas registros deletados | PDF nao gerado ou vazio |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Apenas ativos | PDF com todos os ativos | Correto | A |
| 2 | Mix de ativos e deletados | PDF apenas com ativos | Deletados excluidos | A |
| 3 | Apenas deletados | Mensagem de ausencia | Mensagem exibida | A |

---

## CT-AVB-17 — Limite de registros no relatorio PDF

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-17 |
| Titulo | Limite de registros no relatorio PDF |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T41 — Gerar PDF com registros disponiveis |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Registros | Resultado Esperado |
|--------|-----------|-------------------|
| Minimo | 0 registros | Mensagem de ausencia |
| Minimo com conteudo | 1 registro | PDF gerado |
| Volume normal | 100 registros | PDF gerado sem degradacao |
| Volume alto | 1000 registros | PDF gerado com tempo aceitavel |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| 1 | 0 | Mensagem de ausencia | C |
| 2 | 1 | PDF gerado | C |
| 3 | 100 | PDF gerado normalmente | C |
| 4 | 1000 | PDF gerado em tempo aceitavel | C |

---

## CT-AVB-18 — Tempo maximo de geracao do PDF

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-18 |
| Titulo | Tempo maximo de geracao do PDF |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF12 — Geracao assincrona de PDF |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do limite | 9 segundos | PDF disponibilizado no prazo |
| No limite | 10 segundos | PDF disponibilizado no limite |
| Acima do limite | 11 segundos | Timeout exibido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Estado |
|------|-------|--------------------|--------|
| 1 | 9s | PDF disponibilizado | C |
| 2 | 10s | PDF no limite | C |
| 3 | 11s | Timeout exibido | C |

---

## CT-TD-17 — Combinacoes de acesso de membro removido

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-17 |
| Titulo | Combinacoes de acesso de membro removido |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF41 — Acesso de membro removido |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F41 — Membro removido acessa workspace |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario autenticado | Sim | Sim | Sim |
| Usuario e membro ativo | Sim | Nao | Nao |
| Token ainda valido | Sim | Sim | Nao |
| Acesso permitido | Sim | Nao | Nao |
| HTTP 403 retornado | Nao | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| Regra 1 | Membro ativo com token valido | Acesso concedido | P |
| Regra 2 | Membro removido com token ainda valido | HTTP 403 | P |
| Regra 3 | Membro removido com token expirado | HTTP 401 | P |

---

## CT-TD-18 — Combinacoes de carga e desempenho do sistema

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-18 |
| Titulo | Combinacoes de carga e desempenho do sistema |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF43 — Carga com 1000 usuarios simultaneos |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F43 — Escalabilidade insuficiente |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuarios simultaneos ate 100 | Sim | Nao | Nao |
| Usuarios simultaneos ate 1000 | Nao | Sim | Nao |
| Usuarios simultaneos acima de 1000 | Nao | Nao | Sim |
| Tempo de resposta dentro do limite | Sim | Sim | Nao |
| Degradacao de desempenho | Nao | Nao | Sim |

### Casos de Teste

| Caso | Usuarios | Resultado Esperado | Estado |
|------|----------|-------------------|--------|
| Regra 1 | Ate 100 | Tempo dentro do limite | P |
| Regra 2 | Ate 1000 | Tempo dentro do limite | P |
| Regra 3 | Acima de 1000 | Degradacao identificada | P |