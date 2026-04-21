# FMEA - Analise dos Modos de Falha e seus Efeitos

**Projeto:** Elo de Cuidado
**Grupo:** 10 - UCB 2026
**Referencias:** CARPINETTI (2016); LOZADA; AFFONSO; PEZZATTO (2018)

---

## 1. Introducao

A FMEA (Failure Mode and Effects Analysis) e uma tecnica estruturada de gestao da qualidade utilizada para identificar, de forma proativa, os potenciais modos de falha de um sistema, seus efeitos e causas, permitindo priorizar acoes de prevencao e controle antes que as falhas ocorram (CARPINETTI, 2016).

Cada modo de falha e avaliado por tres indices numa escala de 1 a 10:

| Indice | Significado |
|--------|-------------|
| S - Severidade | Gravidade do efeito da falha para o usuario ou sistema |
| O - Ocorrencia | Probabilidade de a causa ocorrer |
| D - Deteccao | Capacidade dos controles atuais de detectar a falha antes que chegue ao usuario |

O RPN (Risk Priority Number) e calculado como RPN = S x O x D. Quanto maior o RPN, maior a prioridade de acao (LOZADA; AFFONSO; PEZZATTO, 2018).

---

## 2. Criterios de Classificacao

| Classificacao | Faixa de RPN | Acao |
|---------------|-------------|------|
| BAIXO | RPN menor que 50 | Monitorar |
| MEDIO | entre 50 e 99 | Planejar acao de melhoria |
| ALTO | entre 100 e 199 | Acao prioritaria no proximo sprint |
| CRITICO | RPN maior ou igual a 200 | Acao imediata obrigatoria |

---

## 3. Tabela FMEA

### Modo de Falha 1 - Token JWT nao validado

| Campo | Descricao |
|-------|-----------|
| Funcao | Autenticacao de Usuario (HU-02) |
| Modo de Falha | Token JWT expirado nao rejeitado ou acesso sem credenciais validas |
| Efeito | Acesso indevido a dados sensiveis de saude e violacao de privacidade (LGPD) |
| Causa | Validacao ausente ou falha na verificacao do JWT e sessao nao encerrada apos expiracao |
| Controle de Prevencao | Autenticacao JWT obrigatoria (RNF-003) e bcrypt nas senhas |
| Controle de Deteccao | Testes manuais de acesso sem login e revisao de endpoints (RNF-002) |
| Severidade (S) | 9 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 81 |
| Risco | MEDIO |
| Acao Recomendada | Implementar middleware de validacao JWT em todas as rotas protegidas e configurar TTL do token e testes automatizados de seguranca |
| Responsavel | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 27 |
| Referencia | HU-02, RN-013, RNF-002, RNF-003 |

### Modo de Falha 2 - Sem bloqueio por forca bruta

| Campo | Descricao |
|-------|-----------|
| Funcao | Autenticacao de Usuario (HU-02) |
| Modo de Falha | Ausencia de bloqueio apos multiplas tentativas de login incorretas |
| Efeito | Ataque de forca bruta e comprometimento de contas de cuidadores |
| Causa | Logica de bloqueio nao implementada no back-end |
| Controle de Prevencao | Cenario 3 HU-02 preve bloqueio de 15 min apos 5 tentativas |
| Controle de Deteccao | Testes manuais de tentativas repetidas |
| Severidade (S) | 8 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 4 |
| RPN | 128 |
| Risco | ALTO |
| Acao Recomendada | Implementar contador de tentativas falhas com bloqueio temporario de 15 min e logar evento no AuditLog |
| Responsavel | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 32 |
| Referencia | HU-02, RNF-003 |

### Modo de Falha 3 - Workspace sem sujeito acompanhado

| Campo | Descricao |
|-------|-----------|
| Funcao | Criacao de Workspace (HU-01) |
| Modo de Falha | Workspace criado sem sujeito acompanhado definido |
| Efeito | Workspace inconsistente e impossibilidade de registrar entradas vinculadas ao sujeito |
| Causa | Validacao de campos obrigatorios ausente no front-end ou back-end |
| Controle de Prevencao | Cenario 3 HU-01 preve bloqueio com destaque de campo e RN-002 |
| Controle de Deteccao | Testes de formulario com campos em branco |
| Severidade (S) | 7 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 63 |
| Risco | MEDIO |
| Acao Recomendada | Validacao client-side e server-side do campo sujeito e flag is_subject obrigatoria na criacao |
| Responsavel | Dev Full-stack |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 21 |
| Referencia | HU-01, RN-001, RN-002 |

### Modo de Falha 4 - Codigo de convite expirado aceito

| Campo | Descricao |
|-------|-----------|
| Funcao | Ingresso por Convite (HU-03) |
| Modo de Falha | Codigo de convite expirado ou invalido aceito pelo sistema |
| Efeito | Ingresso nao autorizado ao workspace e comprometimento de dados de saude |
| Causa | Ausencia de verificacao do campo expires_at antes de adicionar membro |
| Controle de Prevencao | RN-004 expiracao de 24h e RN-005 reutilizacao proibida |
| Controle de Deteccao | Testes com codigos expirados e inexistentes (Cenarios 2 e 3 HU-03) |
| Severidade (S) | 8 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 72 |
| Risco | MEDIO |
| Acao Recomendada | Verificar expires_at no servidor antes de qualquer inclusao e invalidar codigo apos uso e retornar mensagens de erro especificas |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 24 |
| Referencia | HU-03, RN-004, RN-005 |

### Modo de Falha 5 - Entrada com campos em branco

| Campo | Descricao |
|-------|-----------|
| Funcao | Registro de Entrada no Diario (HU-04) |
| Modo de Falha | Entrada salva com campos obrigatorios em branco |
| Efeito | Historico de saude incompleto e dificuldade de interpretacao clinica |
| Causa | Falta de validacao server-side e dependencia exclusiva do front-end |
| Controle de Prevencao | Cenario 2 HU-04 preve bloqueio e destaque de campos |
| Controle de Deteccao | Testes de submissao com campos vazios |
| Severidade (S) | 7 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 3 |
| RPN | 84 |
| Risco | MEDIO |
| Acao Recomendada | Validacao obrigatoria no back-end independente do front-end e retornar HTTP 400 com detalhes |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 28 |
| Referencia | HU-04, RN-013 |

### Modo de Falha 6 - author_id incorreto

| Campo | Descricao |
|-------|-----------|
| Funcao | Registro de Entrada no Diario (HU-04) |
| Modo de Falha | Registro associado ao autor errado (author_id incorreto) |
| Efeito | Perda de rastreabilidade e auditoria comprometida e responsabilizacao incorreta |
| Causa | Extracao do author_id do payload em vez do token JWT autenticado |
| Controle de Prevencao | Token JWT como unica fonte de identidade do autor |
| Controle de Deteccao | Revisao de codigo e testes de autoria |
| Severidade (S) | 9 |
| Ocorrencia (O) | 2 |
| Deteccao (D) | 4 |
| RPN | 72 |
| Risco | MEDIO |
| Acao Recomendada | Extrair author_id exclusivamente do contexto de autenticacao (claims do JWT) e proibir envio de author_id pelo cliente |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 18 |
| Referencia | HU-04, RN-010 |

### Modo de Falha 7 - Nao-autor edita registro alheio

| Campo | Descricao |
|-------|-----------|
| Funcao | Edicao de Registro (HU-06) |
| Modo de Falha | Membro nao-autor consegue editar registro de outro usuario |
| Efeito | Adulteracao do historico de saude e violacao de integridade dos dados |
| Causa | Verificacao de autoridade ausente ou bypassavel no endpoint de edicao |
| Controle de Prevencao | RN-008 apenas autor pode editar e RoleGuard no front-end |
| Controle de Deteccao | Testes manuais via Swagger sem token do autor (Cenario 2 HU-06) |
| Severidade (S) | 9 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 81 |
| Risco | MEDIO |
| Acao Recomendada | Verificacao server-side do author_id vs usuario autenticado e retornar HTTP 403 e registrar tentativa no AuditLog |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 27 |
| Referencia | HU-06, RN-008, RN-010 |

### Modo de Falha 8 - Exclusao fisica em vez de logica

| Campo | Descricao |
|-------|-----------|
| Funcao | Exclusao de Registro (HU-07) |
| Modo de Falha | Registro excluido fisicamente em vez de receber status deleted |
| Efeito | Perda irreversivel de dados de auditoria e nao conformidade com RN-006 |
| Causa | Implementacao de DELETE fisico no repositorio em vez de UPDATE de status |
| Controle de Prevencao | RN-006 exclusao logica obrigatoria e documentacao de arquitetura |
| Controle de Deteccao | Verificacao direta no banco apos exclusao |
| Severidade (S) | 8 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 4 |
| RPN | 96 |
| Risco | MEDIO |
| Acao Recomendada | Implementar soft-delete via UPDATE status=deleted mais deleted_at e proibir DELETE fisico na camada de repositorio |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 24 |
| Referencia | HU-07, RN-006, RN-007, RN-010 |

### Modo de Falha 9 - Membro comum exclui registro alheio

| Campo | Descricao |
|-------|-----------|
| Funcao | Exclusao de Registro (HU-07) |
| Modo de Falha | Membro comum exclui registro de outro usuario sem ser administrador |
| Efeito | Comprometimento do historico colaborativo e perda de informacoes de saude |
| Causa | Ausencia de verificacao de papel (role) no endpoint de exclusao |
| Controle de Prevencao | RN-007 apenas autor ou admin podem excluir e RoleGuard |
| Controle de Deteccao | Testes com membro comum tentando excluir registro alheio |
| Severidade (S) | 8 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 72 |
| Risco | MEDIO |
| Acao Recomendada | Verificacao dupla server-side: author_id igual usuario autenticado OU role igual ADMIN e retornar HTTP 403 |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 24 |
| Referencia | HU-07, RN-007 |

### Modo de Falha 10 - AuditLog incompleto

| Campo | Descricao |
|-------|-----------|
| Funcao | Registro de Auditoria (RN-010) |
| Modo de Falha | Acao sensivel nao registrada no AuditLog |
| Efeito | Perda de rastreabilidade e nao conformidade legal e impossibilidade de investigacao de incidentes |
| Causa | Chamada ao AuditLog omitida na camada de servico ou falha de transacao |
| Controle de Prevencao | RN-010 100% das acoes sensiveis devem ser registradas e RNF-006 |
| Controle de Deteccao | Verificacao direta na tabela AuditLog apos acoes (criterio RNF-006: 100%) |
| Severidade (S) | 8 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 4 |
| RPN | 128 |
| Risco | ALTO |
| Acao Recomendada | Implementar registro de auditoria como parte da mesma transacao da acao e usar padrao de interceptor na camada de servico |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 32 |
| Referencia | RN-010, RNF-006, HU-06, HU-07 |

### Modo de Falha 11 - PDF com dados de workspace errado

| Campo | Descricao |
|-------|-----------|
| Funcao | Geracao de Relatorio PDF (HU-09) |
| Modo de Falha | PDF gerado com dados de workspace incorreto |
| Efeito | Compartilhamento de informacoes erradas com profissional de saude e risco clinico |
| Causa | Ausencia de validacao de vinculo do usuario ao workspace antes de gerar relatorio |
| Controle de Prevencao | WorkspaceGuard valida acesso e RNF-003 |
| Controle de Deteccao | Testes de geracao com usuario de outro workspace |
| Severidade (S) | 9 |
| Ocorrencia (O) | 2 |
| Deteccao (D) | 3 |
| RPN | 54 |
| Risco | MEDIO |
| Acao Recomendada | Validar pertencimento ao workspace antes de iniciar geracao e filtrar registros por workspace_id no servidor |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 18 |
| Referencia | HU-09, RN-013, RNF-002 |

### Modo de Falha 12 - PDF bloqueia a interface

| Campo | Descricao |
|-------|-----------|
| Funcao | Geracao de Relatorio PDF (HU-09) |
| Modo de Falha | Geracao de PDF bloqueia a interface do usuario |
| Efeito | Experiencia degradada e impossibilidade de uso durante geracao e abandono da funcionalidade |
| Causa | Processamento sincrono do Typst sem feedback ao usuario |
| Controle de Prevencao | Cenario 3 HU-09 exige processamento assincrono com indicador de carregamento |
| Controle de Deteccao | Testes de UX durante geracao de relatorio extenso |
| Severidade (S) | 5 |
| Ocorrencia (O) | 5 |
| Deteccao (D) | 4 |
| RPN | 100 |
| Risco | ALTO |
| Acao Recomendada | Implementar geracao assincrona com indicador de progresso e timeout de 10s conforme HU-09 |
| Responsavel | Dev Full-stack |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 40 |
| Referencia | HU-09, RNF-001 |

### Modo de Falha 13 - Dados nao removidos completamente LGPD

| Campo | Descricao |
|-------|-----------|
| Funcao | Exclusao de Dados LGPD (HU-05) |
| Modo de Falha | Dados do usuario nao removidos completamente apos solicitacao LGPD |
| Efeito | Violacao da LGPD (Lei 13.709/2018) e exposicao a penalidades legais e perda de confianca |
| Causa | Exclusao parcial com entidades relacionadas nao cascateadas |
| Controle de Prevencao | RN-011 exclusao completa e irreversivel e Cenario 1 HU-05 |
| Controle de Deteccao | Verificacao direta no banco apos exclusao e revisao de codigo de cascata |
| Severidade (S) | 10 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 90 |
| Risco | MEDIO |
| Acao Recomendada | Implementar cascata de exclusao em todas as tabelas relacionadas ao usuario e confirmar remocao de todas as entidades |
| Responsavel | Dev Back-end e DPO |
| Prazo | Sprint 4 |
| RPN Pos-Acao | 30 |
| Referencia | HU-05, RN-011, RN-012 |

### Modo de Falha 14 - Admin exclui conta sem transferir administracao

| Campo | Descricao |
|-------|-----------|
| Funcao | Exclusao de Dados LGPD (HU-05) |
| Modo de Falha | Administrador exclui conta sem transferir administracao do workspace |
| Efeito | Workspace orfao e outros membros perdem acesso aos dados de saude |
| Causa | Ausencia de verificacao de papel de admin antes de prosseguir com exclusao |
| Controle de Prevencao | Cenario 3 HU-05 sistema deve bloquear e solicitar transferencia |
| Controle de Deteccao | Teste de fluxo de exclusao como admin com membros ativos |
| Severidade (S) | 8 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 3 |
| RPN | 96 |
| Risco | MEDIO |
| Acao Recomendada | Verificar role ADMIN e membros ativos antes de iniciar exclusao e exibir aviso e bloquear fluxo ate transferencia |
| Responsavel | Dev Back-end |
| Prazo | Sprint 4 |
| RPN Pos-Acao | 24 |
| Referencia | HU-05, RN-001, RN-012 |

### Modo de Falha 15 - Perda de dados com reinicializacao Docker

| Campo | Descricao |
|-------|-----------|
| Funcao | Persistencia de Dados - Infraestrutura (RNF-005) |
| Modo de Falha | Dados perdidos apos reinicializacao dos containers Docker |
| Efeito | Perda de historico de saude e indisponibilidade do sistema |
| Causa | Volume Docker nao configurado e MariaDB sem mapeamento persistente |
| Controle de Prevencao | RNF-005 volume Docker mapeado para o host e Docker Compose |
| Controle de Deteccao | Testes de reinicializacao em ambiente Docker |
| Severidade (S) | 9 |
| Ocorrencia (O) | 2 |
| Deteccao (D) | 4 |
| RPN | 72 |
| Risco | MEDIO |
| Acao Recomendada | Configurar volume Docker persistente no docker-compose.yml e documentar e validar mapeamento em testes de infraestrutura |
| Responsavel | Dev DevOps |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 18 |
| Referencia | RNF-005, RNF-009 |

### Modo de Falha 16 - Tempo de resposta acima de 150 ms

| Campo | Descricao |
|-------|-----------|
| Funcao | Desempenho das Operacoes (RNF-001) |
| Modo de Falha | Tempo de resposta superior a 150 ms nas operacoes principais |
| Efeito | Experiencia degradada e abandono da plataforma e impacto em cuidados urgentes |
| Causa | Consultas SQL nao otimizadas e ausencia de indices e processamento sincrono excessivo |
| Controle de Prevencao | Meta de 150 ms para 90% das requisicoes (RNF-001) |
| Controle de Deteccao | Testes via Network do navegador e Swagger e monitoramento |
| Severidade (S) | 6 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 4 |
| RPN | 96 |
| Risco | MEDIO |
| Acao Recomendada | Adicionar indices nas colunas mais consultadas e implementar paginacao no historico e otimizar queries do Entity Framework |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 48 |
| Referencia | RNF-001, RNF-012 |

### Modo de Falha 17 - Incompatibilidade com Firefox ou Edge

| Campo | Descricao |
|-------|-----------|
| Funcao | Compatibilidade de Navegadores (RNF-010) |
| Modo de Falha | Funcionalidades com comportamento incorreto em Firefox ou Edge |
| Efeito | Exclusao de usuarios que nao utilizam Chrome e suporte incompleto |
| Causa | Uso de APIs web nao suportadas em todos os navegadores e falta de testes cross-browser |
| Controle de Prevencao | RNF-010 compatibilidade com Chrome, Edge e Firefox |
| Controle de Deteccao | Testes manuais nos tres navegadores |
| Severidade (S) | 5 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 5 |
| RPN | 100 |
| Risco | ALTO |
| Acao Recomendada | Executar testes manuais e automatizados nos tres navegadores antes de cada release e usar polyfills quando necessario |
| Responsavel | Dev Front-end e QA |
| Prazo | Sprint 4 |
| RPN Pos-Acao | 50 |
| Referencia | RNF-010 |

### Modo de Falha 18 - Link de redefinicao de senha reutilizado

| Campo | Descricao |
|-------|-----------|
| Funcao | Redefinicao de Senha (HU-10) |
| Modo de Falha | Link de redefinicao de senha utilizado mais de uma vez ou apos expiracao |
| Efeito | Possibilidade de redefinicao nao autorizada e comprometimento de conta |
| Causa | Link nao invalidado apos uso ou sem controle de TTL |
| Controle de Prevencao | Cenario 3 HU-10 link valido por 1h e de uso unico |
| Controle de Deteccao | Testes de reuso de link expirado |
| Severidade (S) | 8 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 72 |
| Risco | MEDIO |
| Acao Recomendada | Armazenar token de redefinicao com TTL de 1h e invalidar imediatamente apos uso e invalidar todas as sessoes ativas |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 24 |
| Referencia | HU-10, RN-009 |

---

## 4. Resumo Geral dos RPNs

| N | Modo de Falha | S | O | D | RPN | Risco |
|---|---------------|---|---|---|-----|-------|
| 1 | Token JWT nao validado | 9 | 3 | 3 | 81 | MEDIO |
| 2 | Sem bloqueio por forca bruta | 8 | 4 | 4 | 128 | ALTO |
| 3 | Workspace sem sujeito acompanhado | 7 | 3 | 3 | 63 | MEDIO |
| 4 | Codigo de convite expirado aceito | 8 | 3 | 3 | 72 | MEDIO |
| 5 | Entrada com campos em branco | 7 | 4 | 3 | 84 | MEDIO |
| 6 | author_id incorreto na entrada | 9 | 2 | 4 | 72 | MEDIO |
| 7 | Nao-autor edita registro alheio | 9 | 3 | 3 | 81 | MEDIO |
| 8 | Exclusao fisica em vez de logica | 8 | 3 | 4 | 96 | MEDIO |
| 9 | Membro comum exclui registro alheio | 8 | 3 | 3 | 72 | MEDIO |
| 10 | AuditLog incompleto | 8 | 4 | 4 | 128 | ALTO |
| 11 | PDF com dados de workspace errado | 9 | 2 | 3 | 54 | MEDIO |
| 12 | PDF bloqueia a interface | 5 | 5 | 4 | 100 | ALTO |
| 13 | Dados nao removidos completamente LGPD | 10 | 3 | 3 | 90 | MEDIO |
| 14 | Admin exclui conta sem transferir administracao | 8 | 4 | 3 | 96 | MEDIO |
| 15 | Perda de dados com reinicializacao Docker | 9 | 2 | 4 | 72 | MEDIO |
| 16 | Tempo de resposta acima de 150 ms | 6 | 4 | 4 | 96 | MEDIO |
| 17 | Incompatibilidade com Firefox ou Edge | 5 | 4 | 5 | 100 | ALTO |
| 18 | Link de redefinicao de senha reutilizado | 8 | 3 | 3 | 72 | MEDIO |

---

## 5. Matriz FMEA - Severidade x Ocorrencia

| Coordenada S x O | Produto S x O | Zona | Modos de Falha |
|------------------|--------------|------|----------------|
| S=10, O=3 | 30 | CRITICO | 13 - Dados LGPD incompletos (RPN=90) |
| S=9, O=3 | 27 | CRITICO | 1 - Token JWT (RPN=81) e 7 - Edicao indevida (RPN=81) |
| S=9, O=2 | 18 | ALTO | 6 - author_id errado (RPN=72) e 11 - PDF dados errados (RPN=54) e 15 - Perda dados Docker (RPN=72) |
| S=8, O=4 | 32 | CRITICO | 2 - Forca bruta (RPN=128) e 10 - AuditLog incompleto (RPN=128) e 14 - Admin sem transferencia (RPN=96) |
| S=8, O=3 | 24 | ALTO | 4 - Convite expirado (RPN=72) e 8 - Exclusao fisica (RPN=96) e 9 - Membro exclui alheio (RPN=72) e 18 - Link senha (RPN=72) |
| S=7, O=4 | 28 | CRITICO | 5 - Campos em branco (RPN=84) |
| S=7, O=3 | 21 | ALTO | 3 - Workspace sem sujeito (RPN=63) |
| S=6, O=4 | 24 | ALTO | 16 - Desempenho (RPN=96) |
| S=5, O=5 | 25 | CRITICO | 12 - PDF bloqueia UI (RPN=100) |
| S=5, O=4 | 20 | ALTO | 17 - Incompatibilidade browsers (RPN=100) |

---

## 6. Referencias

- CARPINETTI, Luiz Cesar Ribeiro. Gestao da qualidade. Sao Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Visao - Elo de Cuidado, v1.0, 19/03/2026, Grupo 10, UCB.
- Documento de Requisitos de Software - Elo de Cuidado, v2.0 Entrega Final, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software - Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.
