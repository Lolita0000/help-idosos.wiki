# FMEA – Análise dos Modos de Falha e seus Efeitos

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026
**Referências:** CARPINETTI (2016); LOZADA; AFFONSO; PEZZATTO (2018)

---

## 1. Introdução

A **FMEA (Failure Mode and Effects Analysis)** é uma técnica estruturada de gestão da qualidade utilizada para identificar, de forma proativa, os potenciais modos de falha de um sistema, seus efeitos e causas, permitindo priorizar ações de prevenção e controle antes que as falhas ocorram (CARPINETTI, 2016).

Cada modo de falha é avaliado por três índices numa escala de 1 a 10:

| Índice | Significado |
|--------|-------------|
| S – Severidade | Gravidade do efeito da falha para o usuário ou sistema |
| O – Ocorrência | Probabilidade de a causa ocorrer |
| D – Detecção | Capacidade dos controles atuais de detectar a falha antes que chegue ao usuário |

O **RPN (Risk Priority Number)** é calculado como **RPN = S × O × D**. Quanto maior o RPN, maior a prioridade de ação (LOZADA; AFFONSO; PEZZATTO, 2018).

---

## 2. Critérios de Classificação do RPN

| Classificação | Faixa de RPN | Ação |
|---------------|-------------|------|
| 🟢 BAIXO | RPN < 50 | Monitorar |
| 🟡 MÉDIO | 50 ≤ RPN < 100 | Planejar ação de melhoria |
| 🟠 ALTO | 100 ≤ RPN < 200 | Ação prioritária no próximo sprint |
| 🔴 CRÍTICO | RPN ≥ 200 | Ação imediata obrigatória |

---

## 3. Tabela FMEA

### Modo de Falha 1 – Token JWT não validado

| Campo | Descrição |
|-------|-----------|
| Função | Autenticação de Usuário (HU-02) |
| Modo de Falha | Token JWT expirado não rejeitado ou acesso sem credenciais válidas |
| Efeito | Acesso indevido a dados sensíveis de saúde e violação de privacidade (LGPD) |
| Causa | Validação ausente ou falha na verificação do JWT e sessão não encerrada após expiração |
| Controle de Prevenção | Autenticação JWT obrigatória (RNF-003) e bcrypt nas senhas |
| Controle de Detecção | Testes manuais de acesso sem login e revisão de endpoints (RNF-002) |
| Severidade (S) | 9 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 81 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Implementar middleware de validação JWT em todas as rotas protegidas e configurar TTL do token e testes automatizados de segurança |
| Responsável | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 27 |
| Referência | HU-02, RN-013, RNF-002, RNF-003 |

---

### Modo de Falha 2 – Sem bloqueio por força bruta

| Campo | Descrição |
|-------|-----------|
| Função | Autenticação de Usuário (HU-02) |
| Modo de Falha | Ausência de bloqueio após múltiplas tentativas de login incorretas |
| Efeito | Ataque de força bruta e comprometimento de contas de cuidadores |
| Causa | Lógica de bloqueio não implementada no back-end |
| Controle de Prevenção | Cenário 3 HU-02 prevê bloqueio de 15 min após 5 tentativas |
| Controle de Detecção | Testes manuais de tentativas repetidas |
| Severidade (S) | 8 |
| Ocorrência (O) | 4 |
| Detecção (D) | 4 |
| RPN | 128 |
| Risco | 🟠 ALTO |
| Ação Recomendada | Implementar contador de tentativas falhas com bloqueio temporário de 15 min e logar evento no AuditLog |
| Responsável | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 32 |
| Referência | HU-02, RNF-003 |

---

### Modo de Falha 3 – Workspace sem sujeito acompanhado

| Campo | Descrição |
|-------|-----------|
| Função | Criação de Workspace (HU-01) |
| Modo de Falha | Workspace criado sem sujeito acompanhado definido |
| Efeito | Workspace inconsistente e impossibilidade de registrar entradas vinculadas ao sujeito |
| Causa | Validação de campos obrigatórios ausente no front-end ou back-end |
| Controle de Prevenção | Cenário 3 HU-01 prevê bloqueio com destaque de campo e RN-002 |
| Controle de Detecção | Testes de formulário com campos em branco |
| Severidade (S) | 7 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 63 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Validação client-side e server-side do campo sujeito e flag is_subject obrigatória na criação |
| Responsável | Dev Full-stack |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 21 |
| Referência | HU-01, RN-001, RN-002 |

---

### Modo de Falha 4 – Código de convite expirado aceito

| Campo | Descrição |
|-------|-----------|
| Função | Ingresso por Convite (HU-03) |
| Modo de Falha | Código de convite expirado ou inválido aceito pelo sistema |
| Efeito | Ingresso não autorizado ao workspace e comprometimento de dados de saúde |
| Causa | Ausência de verificação do campo expires_at antes de adicionar membro |
| Controle de Prevenção | RN-004 expiração de 24h e RN-005 reutilização proibida |
| Controle de Detecção | Testes com códigos expirados e inexistentes (Cenários 2 e 3 HU-03) |
| Severidade (S) | 8 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 72 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Verificar expires_at no servidor antes de qualquer inclusão e invalidar código após uso e retornar mensagens de erro específicas |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 24 |
| Referência | HU-03, RN-004, RN-005 |

---

### Modo de Falha 5 – Entrada com campos em branco

| Campo | Descrição |
|-------|-----------|
| Função | Registro de Entrada no Diário (HU-04) |
| Modo de Falha | Entrada salva com campos obrigatórios em branco |
| Efeito | Histórico de saúde incompleto e dificuldade de interpretação clínica |
| Causa | Falta de validação server-side e dependência exclusiva do front-end |
| Controle de Prevenção | Cenário 2 HU-04 prevê bloqueio e destaque de campos |
| Controle de Detecção | Testes de submissão com campos vazios |
| Severidade (S) | 7 |
| Ocorrência (O) | 4 |
| Detecção (D) | 3 |
| RPN | 84 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Validação obrigatória no back-end independente do front-end e retornar HTTP 400 com detalhes |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 28 |
| Referência | HU-04, RN-013 |

---

### Modo de Falha 6 – author_id incorreto

| Campo | Descrição |
|-------|-----------|
| Função | Registro de Entrada no Diário (HU-04) |
| Modo de Falha | Registro associado ao autor errado (author_id incorreto) |
| Efeito | Perda de rastreabilidade e auditoria comprometida e responsabilização incorreta |
| Causa | Extração do author_id do payload em vez do token JWT autenticado |
| Controle de Prevenção | Token JWT como única fonte de identidade do autor |
| Controle de Detecção | Revisão de código e testes de autoria |
| Severidade (S) | 9 |
| Ocorrência (O) | 2 |
| Detecção (D) | 4 |
| RPN | 72 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Extrair author_id exclusivamente do contexto de autenticação (claims do JWT) e proibir envio de author_id pelo cliente |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 18 |
| Referência | HU-04, RN-010 |

---

### Modo de Falha 7 – Não-autor edita registro alheio

| Campo | Descrição |
|-------|-----------|
| Função | Edição de Registro (HU-06) |
| Modo de Falha | Membro não-autor consegue editar registro de outro usuário |
| Efeito | Adulteração do histórico de saúde e violação de integridade dos dados |
| Causa | Verificação de autoridade ausente ou bypassável no endpoint de edição |
| Controle de Prevenção | RN-008 apenas autor pode editar e RoleGuard no front-end |
| Controle de Detecção | Testes manuais via Swagger sem token do autor (Cenário 2 HU-06) |
| Severidade (S) | 9 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 81 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Verificação server-side do author_id vs usuário autenticado e retornar HTTP 403 e registrar tentativa no AuditLog |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 27 |
| Referência | HU-06, RN-008, RN-010 |

---

### Modo de Falha 8 – Exclusão física em vez de lógica

| Campo | Descrição |
|-------|-----------|
| Função | Exclusão de Registro (HU-07) |
| Modo de Falha | Registro excluído fisicamente em vez de receber status deleted |
| Efeito | Perda irreversível de dados de auditoria e não conformidade com RN-006 |
| Causa | Implementação de DELETE físico no repositório em vez de UPDATE de status |
| Controle de Prevenção | RN-006 exclusão lógica obrigatória e documentação de arquitetura |
| Controle de Detecção | Verificação direta no banco após exclusão |
| Severidade (S) | 8 |
| Ocorrência (O) | 3 |
| Detecção (D) | 4 |
| RPN | 96 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Implementar soft-delete via UPDATE status=deleted mais deleted_at e proibir DELETE físico na camada de repositório |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 24 |
| Referência | HU-07, RN-006, RN-007, RN-010 |

---

### Modo de Falha 9 – Membro comum exclui registro alheio

| Campo | Descrição |
|-------|-----------|
| Função | Exclusão de Registro (HU-07) |
| Modo de Falha | Membro comum exclui registro de outro usuário sem ser administrador |
| Efeito | Comprometimento do histórico colaborativo e perda de informações de saúde |
| Causa | Ausência de verificação de papel (role) no endpoint de exclusão |
| Controle de Prevenção | RN-007 apenas autor ou admin podem excluir e RoleGuard |
| Controle de Detecção | Testes com membro comum tentando excluir registro alheio |
| Severidade (S) | 8 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 72 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Verificação dupla server-side: author_id igual ao usuário autenticado OU role igual a ADMIN e retornar HTTP 403 |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 24 |
| Referência | HU-07, RN-007 |

---

### Modo de Falha 10 – AuditLog incompleto

| Campo | Descrição |
|-------|-----------|
| Função | Registro de Auditoria (RN-010) |
| Modo de Falha | Ação sensível não registrada no AuditLog |
| Efeito | Perda de rastreabilidade e não conformidade legal e impossibilidade de investigação de incidentes |
| Causa | Chamada ao AuditLog omitida na camada de serviço ou falha de transação |
| Controle de Prevenção | RN-010 100% das ações sensíveis devem ser registradas e RNF-006 |
| Controle de Detecção | Verificação direta na tabela AuditLog após ações (critério RNF-006: 100%) |
| Severidade (S) | 8 |
| Ocorrência (O) | 4 |
| Detecção (D) | 4 |
| RPN | 128 |
| Risco | 🟠 ALTO |
| Ação Recomendada | Implementar registro de auditoria como parte da mesma transação da ação e usar padrão de interceptor na camada de serviço |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 32 |
| Referência | RN-010, RNF-006, HU-06, HU-07 |

---

### Modo de Falha 11 – PDF com dados de workspace errado

| Campo | Descrição |
|-------|-----------|
| Função | Geração de Relatório PDF (HU-09) |
| Modo de Falha | PDF gerado com dados de workspace incorreto |
| Efeito | Compartilhamento de informações erradas com profissional de saúde e risco clínico |
| Causa | Ausência de validação de vínculo do usuário ao workspace antes de gerar relatório |
| Controle de Prevenção | WorkspaceGuard valida acesso e RNF-003 |
| Controle de Detecção | Testes de geração com usuário de outro workspace |
| Severidade (S) | 9 |
| Ocorrência (O) | 2 |
| Detecção (D) | 3 |
| RPN | 54 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Validar pertencimento ao workspace antes de iniciar geração e filtrar registros por workspace_id no servidor |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 18 |
| Referência | HU-09, RN-013, RNF-002 |

---

### Modo de Falha 12 – PDF bloqueia a interface

| Campo | Descrição |
|-------|-----------|
| Função | Geração de Relatório PDF (HU-09) |
| Modo de Falha | Geração de PDF bloqueia a interface do usuário |
| Efeito | Experiência degradada e impossibilidade de uso durante geração e abandono da funcionalidade |
| Causa | Processamento síncrono do Typst sem feedback ao usuário |
| Controle de Prevenção | Cenário 3 HU-09 exige processamento assíncrono com indicador de carregamento |
| Controle de Detecção | Testes de UX durante geração de relatório extenso |
| Severidade (S) | 5 |
| Ocorrência (O) | 5 |
| Detecção (D) | 4 |
| RPN | 100 |
| Risco | 🟠 ALTO |
| Ação Recomendada | Implementar geração assíncrona com indicador de progresso e timeout de 10s conforme HU-09 |
| Responsável | Dev Full-stack |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 40 |
| Referência | HU-09, RNF-001 |

---

### Modo de Falha 13 – Dados não removidos completamente (LGPD)

| Campo | Descrição |
|-------|-----------|
| Função | Exclusão de Dados LGPD (HU-05) |
| Modo de Falha | Dados do usuário não removidos completamente após solicitação LGPD |
| Efeito | Violação da LGPD (Lei 13.709/2018) e exposição a penalidades legais e perda de confiança |
| Causa | Exclusão parcial com entidades relacionadas não cascateadas |
| Controle de Prevenção | RN-011 exclusão completa e irreversível e Cenário 1 HU-05 |
| Controle de Detecção | Verificação direta no banco após exclusão e revisão de código de cascata |
| Severidade (S) | 10 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 90 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Implementar cascata de exclusão em todas as tabelas relacionadas ao usuário e confirmar remoção de todas as entidades |
| Responsável | Dev Back-end e DPO |
| Prazo | Sprint 4 |
| RPN Pós-Ação | 30 |
| Referência | HU-05, RN-011, RN-012 |

---

### Modo de Falha 14 – Admin exclui conta sem transferir administração

| Campo | Descrição |
|-------|-----------|
| Função | Exclusão de Dados LGPD (HU-05) |
| Modo de Falha | Administrador exclui conta sem transferir administração do workspace |
| Efeito | Workspace órfão e outros membros perdem acesso aos dados de saúde |
| Causa | Ausência de verificação de papel de admin antes de prosseguir com exclusão |
| Controle de Prevenção | Cenário 3 HU-05 sistema deve bloquear e solicitar transferência |
| Controle de Detecção | Teste de fluxo de exclusão como admin com membros ativos |
| Severidade (S) | 8 |
| Ocorrência (O) | 4 |
| Detecção (D) | 3 |
| RPN | 96 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Verificar role ADMIN e membros ativos antes de iniciar exclusão e exibir aviso e bloquear fluxo até transferência |
| Responsável | Dev Back-end |
| Prazo | Sprint 4 |
| RPN Pós-Ação | 24 |
| Referência | HU-05, RN-001, RN-012 |

---

### Modo de Falha 15 – Perda de dados com reinicialização Docker

| Campo | Descrição |
|-------|-----------|
| Função | Persistência de Dados – Infraestrutura (RNF-005) |
| Modo de Falha | Dados perdidos após reinicialização dos containers Docker |
| Efeito | Perda de histórico de saúde e indisponibilidade do sistema |
| Causa | Volume Docker não configurado e MariaDB sem mapeamento persistente |
| Controle de Prevenção | RNF-005 volume Docker mapeado para o host e Docker Compose |
| Controle de Detecção | Testes de reinicialização em ambiente Docker |
| Severidade (S) | 9 |
| Ocorrência (O) | 2 |
| Detecção (D) | 4 |
| RPN | 72 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Configurar volume Docker persistente no docker-compose.yml e documentar e validar mapeamento em testes de infraestrutura |
| Responsável | Dev DevOps |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 18 |
| Referência | RNF-005, RNF-009 |

---

### Modo de Falha 16 – Tempo de resposta acima de 150 ms

| Campo | Descrição |
|-------|-----------|
| Função | Desempenho das Operações (RNF-001) |
| Modo de Falha | Tempo de resposta superior a 150 ms nas operações principais |
| Efeito | Experiência degradada e abandono da plataforma e impacto em cuidados urgentes |
| Causa | Consultas SQL não otimizadas e ausência de índices e processamento síncrono excessivo |
| Controle de Prevenção | Meta de 150 ms para 90% das requisições (RNF-001) |
| Controle de Detecção | Testes via Network do navegador e Swagger e monitoramento |
| Severidade (S) | 6 |
| Ocorrência (O) | 4 |
| Detecção (D) | 4 |
| RPN | 96 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Adicionar índices nas colunas mais consultadas e implementar paginação no histórico e otimizar queries do Entity Framework |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 48 |
| Referência | RNF-001, RNF-012 |

---

### Modo de Falha 17 – Incompatibilidade com Firefox ou Edge

| Campo | Descrição |
|-------|-----------|
| Função | Compatibilidade de Navegadores (RNF-010) |
| Modo de Falha | Funcionalidades com comportamento incorreto em Firefox ou Edge |
| Efeito | Exclusão de usuários que não utilizam Chrome e suporte incompleto |
| Causa | Uso de APIs web não suportadas em todos os navegadores e falta de testes cross-browser |
| Controle de Prevenção | RNF-010 compatibilidade com Chrome, Edge e Firefox |
| Controle de Detecção | Testes manuais nos três navegadores |
| Severidade (S) | 5 |
| Ocorrência (O) | 4 |
| Detecção (D) | 5 |
| RPN | 100 |
| Risco | 🟠 ALTO |
| Ação Recomendada | Executar testes manuais e automatizados nos três navegadores antes de cada release e usar polyfills quando necessário |
| Responsável | Dev Front-end e QA |
| Prazo | Sprint 4 |
| RPN Pós-Ação | 50 |
| Referência | RNF-010 |

---

### Modo de Falha 18 – Link de redefinição de senha reutilizado

| Campo | Descrição |
|-------|-----------|
| Função | Redefinição de Senha (HU-10) |
| Modo de Falha | Link de redefinição de senha utilizado mais de uma vez ou após expiração |
| Efeito | Possibilidade de redefinição não autorizada e comprometimento de conta |
| Causa | Link não invalidado após uso ou sem controle de TTL |
| Controle de Prevenção | Cenário 3 HU-10 link válido por 1h e de uso único |
| Controle de Detecção | Testes de reuso de link expirado |
| Severidade (S) | 8 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 72 |
| Risco | 🟡 MÉDIO |
| Ação Recomendada | Armazenar token de redefinição com TTL de 1h e invalidar imediatamente após uso e invalidar todas as sessões ativas |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 24 |
| Referência | HU-10, RN-009 |

---

## 4. Resumo Geral dos RPNs

| N | Modo de Falha | S | O | D | RPN | Risco |
|---|---------------|---|---|---|-----|-------|
| 1 | Token JWT não validado | 9 | 3 | 3 | 81 | 🟡 MÉDIO |
| 2 | Sem bloqueio por força bruta | 8 | 4 | 4 | 128 | 🟠 ALTO |
| 3 | Workspace sem sujeito acompanhado | 7 | 3 | 3 | 63 | 🟡 MÉDIO |
| 4 | Código de convite expirado aceito | 8 | 3 | 3 | 72 | 🟡 MÉDIO |
| 5 | Entrada com campos em branco | 7 | 4 | 3 | 84 | 🟡 MÉDIO |
| 6 | author_id incorreto na entrada | 9 | 2 | 4 | 72 | 🟡 MÉDIO |
| 7 | Não-autor edita registro alheio | 9 | 3 | 3 | 81 | 🟡 MÉDIO |
| 8 | Exclusão física em vez de lógica | 8 | 3 | 4 | 96 | 🟡 MÉDIO |
| 9 | Membro comum exclui registro alheio | 8 | 3 | 3 | 72 | 🟡 MÉDIO |
| 10 | AuditLog incompleto | 8 | 4 | 4 | 128 | 🟠 ALTO |
| 11 | PDF com dados de workspace errado | 9 | 2 | 3 | 54 | 🟡 MÉDIO |
| 12 | PDF bloqueia a interface | 5 | 5 | 4 | 100 | 🟠 ALTO |
| 13 | Dados não removidos completamente LGPD | 10 | 3 | 3 | 90 | 🟡 MÉDIO |
| 14 | Admin exclui conta sem transferir administração | 8 | 4 | 3 | 96 | 🟡 MÉDIO |
| 15 | Perda de dados com reinicialização Docker | 9 | 2 | 4 | 72 | 🟡 MÉDIO |
| 16 | Tempo de resposta acima de 150 ms | 6 | 4 | 4 | 96 | 🟡 MÉDIO |
| 17 | Incompatibilidade com Firefox ou Edge | 5 | 4 | 5 | 100 | 🟠 ALTO |
| 18 | Link de redefinição de senha reutilizado | 8 | 3 | 3 | 72 | 🟡 MÉDIO |

---

## 5. Matriz FMEA – Severidade × Ocorrência

| Coordenada S × O | Produto S×O | Zona | Modos de Falha |
|------------------|------------|------|----------------|
| S=10, O=3 | 30 | 🔴 CRÍTICO | 13 – Dados LGPD incompletos (RPN=90) |
| S=9, O=3 | 27 | 🔴 CRÍTICO | 1 – Token JWT (RPN=81) e 7 – Edição indevida (RPN=81) |
| S=9, O=2 | 18 | 🟠 ALTO | 6 – author_id errado (RPN=72) e 11 – PDF dados errados (RPN=54) e 15 – Perda dados Docker (RPN=72) |
| S=8, O=4 | 32 | 🔴 CRÍTICO | 2 – Força bruta (RPN=128) e 10 – AuditLog incompleto (RPN=128) e 14 – Admin sem transferência (RPN=96) |
| S=8, O=3 | 24 | 🟠 ALTO | 4 – Convite expirado (RPN=72) e 8 – Exclusão física (RPN=96) e 9 – Membro exclui alheio (RPN=72) e 18 – Link senha (RPN=72) |
| S=7, O=4 | 28 | 🔴 CRÍTICO | 5 – Campos em branco (RPN=84) |
| S=7, O=3 | 21 | 🟠 ALTO | 3 – Workspace sem sujeito (RPN=63) |
| S=6, O=4 | 24 | 🟠 ALTO | 16 – Desempenho (RPN=96) |
| S=5, O=5 | 25 | 🔴 CRÍTICO | 12 – PDF bloqueia UI (RPN=100) |
| S=5, O=4 | 20 | 🟠 ALTO | 17 – Incompatibilidade browsers (RPN=100) |

---

## 6. Referências

- CARPINETTI, Luiz Cesar Ribeiro. **Gestão da qualidade**. São Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. **Sistema de controle da qualidade**. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Visão – Elo de Cuidado, v1.0, 19/03/2026, Grupo 10, UCB.
- Documento de Requisitos de Software – Elo de Cuidado, v2.0 Entrega Final, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software – Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.
