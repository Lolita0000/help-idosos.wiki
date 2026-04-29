# FMEA – Análise dos Modos de Falha e seus Efeitos

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026
**Referências:** CARPINETTI (2016); LOZADA; AFFONSO; PEZZATTO (2018)

---

## 1. Introdução

A FMEA (Failure Mode and Effects Analysis) é uma técnica estruturada de gestão da qualidade utilizada para identificar, de forma proativa, os potenciais modos de falha de um sistema, seus efeitos e causas, permitindo priorizar ações de prevenção e controle antes que as falhas ocorram (CARPINETTI, 2016).

Cada modo de falha é avaliado por três índices numa escala de 1 a 10:

| Índice | Significado |
|--------|-------------|
| S – Severidade | Gravidade do efeito da falha para o usuário ou sistema |
| O – Ocorrência | Probabilidade de a causa ocorrer |
| D – Detecção | Capacidade dos controles atuais de detectar a falha antes que chegue ao usuário |

O RPN (Risk Priority Number) é calculado como RPN = S x O x D. Quanto maior o RPN, maior a prioridade de ação (LOZADA; AFFONSO; PEZZATTO, 2018).

---

## 2. Critérios de Classificação do RPN

| Classificação | Faixa de RPN | Ação |
|---------------|-------------|------|
| BAIXO | RPN menor que 50 | Monitorar |
| MÉDIO | entre 50 e 99 | Planejar ação de melhoria |
| ALTO | entre 100 e 199 | Ação prioritária no próximo sprint |
| CRÍTICO | RPN maior ou igual a 200 | Ação imediata obrigatória |

---

## 3. Tabela FMEA

---

## Responsável: Pedro Antônio Aires Coelho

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
| Risco | MÉDIO |
| Ação Recomendada | Implementar middleware de validação JWT em todas as rotas protegidas e configurar TTL do token |
| Responsável | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 27 |
| Referência | HU-02, RN-013, RNF-002, RNF-003 |

### Modo de Falha 2 – Cadastro com e-mail já existente não bloqueado

| Campo | Descrição |
|-------|-----------|
| Função | Cadastro de Usuário (HU-02) |
| Modo de Falha | Sistema permite cadastro com e-mail já utilizado por outro usuário |
| Efeito | Duplicidade de contas e confusão no controle de acesso |
| Causa | Ausência de verificação de unicidade do e-mail antes de inserir no banco |
| Controle de Prevenção | Cenário 6 HU-02 prevê bloqueio de e-mail duplicado |
| Controle de Detecção | Testes de cadastro com e-mail já existente |
| Severidade (S) | 7 |
| Ocorrência (O) | 4 |
| Detecção (D) | 3 |
| RPN | 84 |
| Risco | MÉDIO |
| Ação Recomendada | Adicionar constraint UNIQUE no campo email do banco e validar no back-end antes de inserir |
| Responsável | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 21 |
| Referência | HU-02, RN-013 |

### Modo de Falha 3 – Senha fraca aceita no cadastro

| Campo | Descrição |
|-------|-----------|
| Função | Cadastro de Usuário (HU-02) |
| Modo de Falha | Sistema aceita senhas fracas sem critérios mínimos de segurança |
| Efeito | Contas vulneráveis a ataques de adivinhação de senha |
| Causa | Ausência de validação de complexidade de senha no back-end |
| Controle de Prevenção | Indicador de força de senha no front-end (Cenário 1 HU-02) |
| Controle de Detecção | Testes de cadastro com senhas simples via Swagger |
| Severidade (S) | 7 |
| Ocorrência (O) | 5 |
| Detecção (D) | 4 |
| RPN | 140 |
| Risco | ALTO |
| Ação Recomendada | Implementar validação de senha no back-end com critérios mínimos de tamanho e complexidade |
| Responsável | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 35 |
| Referência | HU-02, RNF-003 |

### Modo de Falha 4 – Sessão não encerrada após logout

| Campo | Descrição |
|-------|-----------|
| Função | Autenticação de Usuário (HU-02) |
| Modo de Falha | Token JWT permanece válido após o usuário realizar logout |
| Efeito | Acesso não autorizado por terceiros que capturarem o token após o logout |
| Causa | Token não invalidado no servidor após logout pois JWT é stateless por padrão |
| Controle de Prevenção | Documentação de arquitetura prevê autenticação JWT |
| Controle de Detecção | Testes de uso de token após logout via Swagger |
| Severidade (S) | 8 |
| Ocorrência (O) | 4 |
| Detecção (D) | 4 |
| RPN | 128 |
| Risco | ALTO |
| Ação Recomendada | Implementar lista de tokens invalidados (blacklist) ou usar refresh tokens de curta duração |
| Responsável | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 32 |
| Referência | HU-02, RN-013, RNF-003 |

### Modo de Falha 5 – Dados de perfil atualizados sem confirmação de senha

| Campo | Descrição |
|-------|-----------|
| Função | Perfil de Usuário (HU-02) |
| Modo de Falha | Usuário consegue alterar e-mail ou senha sem confirmar a senha atual |
| Efeito | Alteração não autorizada de dados de conta em caso de sessão aberta por terceiro |
| Causa | Ausência de verificação da senha atual antes de salvar alterações sensíveis |
| Controle de Prevenção | Tela de perfil com campos de edição (ProfilePage) |
| Controle de Detecção | Testes manuais de alteração de dados sem confirmação |
| Severidade (S) | 7 |
| Ocorrência (O) | 3 |
| Detecção (D) | 4 |
| RPN | 84 |
| Risco | MÉDIO |
| Ação Recomendada | Exigir confirmação da senha atual antes de salvar alterações de e-mail ou senha |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 28 |
| Referência | HU-02, RNF-002 |

---

## Responsável: Gabriel Eduardo Barbosa da Silva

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
| Risco | MÉDIO |
| Ação Recomendada | Extrair author_id exclusivamente do contexto de autenticação (claims do JWT) e proibir envio pelo cliente |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 18 |
| Referência | HU-04, RN-010 |

### Modo de Falha 7 – Categoria de entrada não validada

| Campo | Descrição |
|-------|-----------|
| Função | Registro de Entrada no Diário (HU-04) |
| Modo de Falha | Entrada registrada com categoria inválida ou não prevista no sistema |
| Efeito | Histórico com dados inconsistentes e dificuldade de filtragem por categoria |
| Causa | Ausência de validação do campo categoria no back-end |
| Controle de Prevenção | Cenário 4 HU-04 prevê seleção de categoria por lista predefinida |
| Controle de Detecção | Testes de submissão com categorias inválidas via Swagger |
| Severidade (S) | 6 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 54 |
| Risco | MÉDIO |
| Ação Recomendada | Validar no back-end se o valor de categoria pertence ao enum predefinido e retornar HTTP 400 caso inválido |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 18 |
| Referência | HU-04, RN-013 |

### Modo de Falha 8 – Histórico exibe registros deletados

| Campo | Descrição |
|-------|-----------|
| Função | Visualização do Histórico (HU-08) |
| Modo de Falha | Registros com status deleted aparecem no histórico para os membros |
| Efeito | Confusão para os usuários e exposição de registros que deveriam estar ocultos |
| Causa | Ausência de filtro de status na query de listagem do histórico |
| Controle de Prevenção | RN-006 exclusão lógica e Cenário 1 HU-08 |
| Controle de Detecção | Testes de visualização após exclusão de registros |
| Severidade (S) | 7 |
| Ocorrência (O) | 3 |
| Detecção (D) | 2 |
| RPN | 42 |
| Risco | BAIXO |
| Ação Recomendada | Adicionar filtro WHERE status != deleted em todas as queries de listagem do histórico |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 14 |
| Referência | HU-08, RN-006 |

### Modo de Falha 9 – Filtro por categoria não funciona corretamente

| Campo | Descrição |
|-------|-----------|
| Função | Visualização do Histórico (HU-08) |
| Modo de Falha | Filtro por categoria retorna registros de categorias erradas ou todos os registros |
| Efeito | Usuário não consegue localizar informações específicas no histórico |
| Causa | Lógica de filtro implementada incorretamente na query ou no front-end |
| Controle de Prevenção | Cenário 3 HU-08 prevê filtro por categoria |
| Controle de Detecção | Testes de filtragem com cada categoria disponível |
| Severidade (S) | 6 |
| Ocorrência (O) | 3 |
| Detecção (D) | 2 |
| RPN | 36 |
| Risco | BAIXO |
| Ação Recomendada | Implementar e testar a lógica de filtro por categoria tanto no front-end quanto na query do back-end |
| Responsável | Dev Full-stack |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 12 |
| Referência | HU-08 |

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
| Risco | ALTO |
| Ação Recomendada | Implementar registro de auditoria como parte da mesma transação da ação e usar padrão de interceptor na camada de serviço |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 32 |
| Referência | RN-010, RNF-006, HU-06, HU-07 |

---

## Responsável: Anna Julia Curcio Marques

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
| Risco | MÉDIO |
| Ação Recomendada | Validar pertencimento ao workspace antes de iniciar geração e filtrar registros por workspace_id no servidor |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 18 |
| Referência | HU-09, RN-013, RNF-002 |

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
| Risco | ALTO |
| Ação Recomendada | Implementar geração assíncrona com indicador de progresso e timeout de 10s conforme HU-09 |
| Responsável | Dev Full-stack |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 40 |
| Referência | HU-09, RNF-001 |

### Modo de Falha 13 – PDF gerado sem registros do período

| Campo | Descrição |
|-------|-----------|
| Função | Geração de Relatório PDF (HU-09) |
| Modo de Falha | PDF gerado mesmo quando não há registros no período selecionado |
| Efeito | Relatório em branco ou com dados vazios entregue ao profissional de saúde |
| Causa | Ausência de verificação de existência de registros antes de acionar o Typst |
| Controle de Prevenção | Cenário 2 HU-09 prevê mensagem de ausência de dados |
| Controle de Detecção | Testes de geração com workspace sem registros |
| Severidade (S) | 6 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 54 |
| Risco | MÉDIO |
| Ação Recomendada | Verificar existência de registros antes de acionar geração e exibir mensagem informativa ao usuário |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 18 |
| Referência | HU-09 |

### Modo de Falha 14 – Convite gerado por membro não administrador

| Campo | Descrição |
|-------|-----------|
| Função | Gestão de Convites (HU-03) |
| Modo de Falha | Membro comum consegue gerar código de convite sem ser administrador |
| Efeito | Ingresso não controlado de novos membros no workspace |
| Causa | Ausência de verificação de papel (role) no endpoint de geração de convite |
| Controle de Prevenção | RN-001 apenas administrador gerencia membros e convites |
| Controle de Detecção | Testes de geração de convite com token de membro comum via Swagger |
| Severidade (S) | 8 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 72 |
| Risco | MÉDIO |
| Ação Recomendada | Verificar role ADMIN no endpoint de geração de convite e retornar HTTP 403 para membros comuns |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 24 |
| Referência | HU-03, RN-001, RN-004 |

### Modo de Falha 15 – Perda de dados com reinicialização Docker

| Campo | Descrição |
|-------|-----------|
| Função | Persistência de Dados — Infraestrutura (RNF-005) |
| Modo de Falha | Dados perdidos após reinicialização dos containers Docker |
| Efeito | Perda de histórico de saúde e indisponibilidade do sistema |
| Causa | Volume Docker não configurado e MariaDB sem mapeamento persistente |
| Controle de Prevenção | RNF-005 volume Docker mapeado para o host e Docker Compose |
| Controle de Detecção | Testes de reinicialização em ambiente Docker |
| Severidade (S) | 9 |
| Ocorrência (O) | 2 |
| Detecção (D) | 4 |
| RPN | 72 |
| Risco | MÉDIO |
| Ação Recomendada | Configurar volume Docker persistente no docker-compose.yml e validar mapeamento em testes de infraestrutura |
| Responsável | Dev DevOps |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 18 |
| Referência | RNF-005, RNF-009 |

---

## Responsável: Ana Luiza Rodrigues Machado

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
| Risco | MÉDIO |
| Ação Recomendada | Adicionar índices nas colunas mais consultadas e implementar paginação no histórico e otimizar queries do Entity Framework |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 48 |
| Referência | RNF-001, RNF-012 |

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
| Risco | ALTO |
| Ação Recomendada | Executar testes manuais e automatizados nos três navegadores antes de cada release e usar polyfills quando necessário |
| Responsável | Dev Front-end e QA |
| Prazo | Sprint 4 |
| RPN Pós-Ação | 50 |
| Referência | RNF-010 |

### Modo de Falha 18 – Interface não responsiva em dispositivos móveis

| Campo | Descrição |
|-------|-----------|
| Função | Usabilidade (RNF-004) |
| Modo de Falha | Interface quebrada ou ilegível em telas de dispositivos móveis |
| Efeito | Impossibilidade de uso por cuidadores que acessam pelo celular |
| Causa | Ausência de design responsivo e falta de testes em resoluções menores |
| Controle de Prevenção | RNF-004 interface acessível e navegação simplificada |
| Controle de Detecção | Testes manuais em dispositivos móveis e emuladores |
| Severidade (S) | 7 |
| Ocorrência (O) | 4 |
| Detecção (D) | 3 |
| RPN | 84 |
| Risco | MÉDIO |
| Ação Recomendada | Implementar design responsivo com CSS media queries e testar em diferentes resoluções de tela |
| Responsável | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 28 |
| Referência | RNF-004, RNF-010 |

### Modo de Falha 19 – Mensagens de erro genéricas sem orientação ao usuário

| Campo | Descrição |
|-------|-----------|
| Função | Usabilidade (RNF-004) |
| Modo de Falha | Sistema exibe mensagens de erro genéricas sem indicar o que o usuário deve fazer |
| Efeito | Confusão do usuário e abandono da tarefa e necessidade de suporte técnico |
| Causa | Tratamento de erros no front-end sem personalização das mensagens |
| Controle de Prevenção | Cenários de erro nas HUs especificam mensagens claras |
| Controle de Detecção | Testes de usabilidade com usuários reais |
| Severidade (S) | 5 |
| Ocorrência (O) | 5 |
| Detecção (D) | 3 |
| RPN | 75 |
| Risco | MÉDIO |
| Ação Recomendada | Mapear todos os códigos de erro da API e exibir mensagens específicas e orientativas para cada situação |
| Responsável | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 25 |
| Referência | RNF-004 |

### Modo de Falha 20 – Tempo de carregamento inicial elevado

| Campo | Descrição |
|-------|-----------|
| Função | Desempenho do Front-end (RNF-001) |
| Modo de Falha | Página inicial da SPA demora mais de 3 segundos para carregar |
| Efeito | Experiência ruim no primeiro acesso e possível abandono da plataforma |
| Causa | Bundle JavaScript não otimizado e ausência de lazy loading |
| Controle de Prevenção | Arquitetura SPA com React prevê carregamento eficiente |
| Controle de Detecção | Testes de performance com Lighthouse e Network do navegador |
| Severidade (S) | 5 |
| Ocorrência (O) | 4 |
| Detecção (D) | 3 |
| RPN | 60 |
| Risco | MÉDIO |
| Ação Recomendada | Implementar code splitting e lazy loading nos componentes React e otimizar o bundle com tree shaking |
| Responsável | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 20 |
| Referência | RNF-001 |

---

## Responsável: Flavio Oliveira Morais Leite

### Modo de Falha 21 – Membro acessa workspace do qual não faz parte

| Campo | Descrição |
|-------|-----------|
| Função | Controle de Acesso (RNF-002) |
| Modo de Falha | Usuário autenticado consegue acessar dados de workspace do qual não é membro |
| Efeito | Violação de privacidade e acesso indevido a dados de saúde de terceiros |
| Causa | Ausência de verificação de pertencimento ao workspace nos endpoints de dados |
| Controle de Prevenção | WorkspaceGuard verifica pertencimento antes de liberar acesso |
| Controle de Detecção | Testes manuais de acesso com usuário não membro via Swagger |
| Severidade (S) | 9 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 81 |
| Risco | MÉDIO |
| Ação Recomendada | Implementar verificação de pertencimento ao workspace em todos os endpoints que retornam dados do workspace |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 27 |
| Referência | RNF-002, RN-013 |

### Modo de Falha 22 – Dados de saúde expostos em logs do sistema

| Campo | Descrição |
|-------|-----------|
| Função | Segurança dos Dados (RNF-002) |
| Modo de Falha | Informações sensíveis de saúde registradas em logs de debug acessíveis |
| Efeito | Exposição de dados de saúde em logs do servidor e violação de privacidade |
| Causa | Uso de logs de debug que imprimem payloads completos das requisições |
| Controle de Prevenção | Conformidade com LGPD e RNF-002 |
| Controle de Detecção | Revisão de código e auditoria dos logs gerados em produção |
| Severidade (S) | 8 |
| Ocorrência (O) | 3 |
| Detecção (D) | 5 |
| RPN | 120 |
| Risco | ALTO |
| Ação Recomendada | Remover logs de debug com dados sensíveis e implementar política de logging que omite campos de saúde |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 40 |
| Referência | RNF-002, RN-011 |

### Modo de Falha 23 – Transferência de administração para usuário inválido

| Campo | Descrição |
|-------|-----------|
| Função | Gestão de Membros (HU-01) |
| Modo de Falha | Administrador transfere o papel de admin para um usuário que não é membro do workspace |
| Efeito | Workspace sem administrador válido e perda de controle de acesso |
| Causa | Ausência de validação de pertencimento do novo admin antes da transferência |
| Controle de Prevenção | RN-001 cada workspace possui exatamente um administrador responsável |
| Controle de Detecção | Testes de transferência com IDs de usuários não membros |
| Severidade (S) | 8 |
| Ocorrência (O) | 2 |
| Detecção (D) | 3 |
| RPN | 48 |
| Risco | BAIXO |
| Ação Recomendada | Validar que o novo administrador é membro ativo do workspace antes de concluir a transferência |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 16 |
| Referência | HU-01, RN-001 |

### Modo de Falha 24 – Indisponibilidade do sistema fora do limite de 99,98%

| Campo | Descrição |
|-------|-----------|
| Função | Disponibilidade do Sistema (RNF-011) |
| Modo de Falha | Sistema fica indisponível por período superior ao limite de 1h45min por ano |
| Efeito | Cuidadores sem acesso ao histórico em momentos críticos de atendimento |
| Causa | Ausência de monitoramento e ausência de estratégia de recuperação de falhas |
| Controle de Prevenção | RNF-011 disponibilidade de 99,98% e infraestrutura Docker Compose |
| Controle de Detecção | Monitoramento contínuo de uptime do sistema |
| Severidade (S) | 8 |
| Ocorrência (O) | 3 |
| Detecção (D) | 4 |
| RPN | 96 |
| Risco | MÉDIO |
| Ação Recomendada | Implementar monitoramento de uptime e configurar alertas de indisponibilidade e plano de recuperação de falhas |
| Responsável | Dev DevOps |
| Prazo | Sprint 4 |
| RPN Pós-Ação | 32 |
| Referência | RNF-011 |

### Modo de Falha 25 – Vazamento de memória durante uso contínuo

| Campo | Descrição |
|-------|-----------|
| Função | Eficiência de Recursos (RNF-008) |
| Modo de Falha | Sistema apresenta crescimento anormal de uso de memória após 30 minutos de uso contínuo |
| Efeito | Degradação progressiva de desempenho e possível crash do servidor |
| Causa | Conexões de banco de dados não encerradas ou objetos não liberados da memória |
| Controle de Prevenção | RNF-008 sistema não deve apresentar vazamentos de memória |
| Controle de Detecção | Monitoramento de uso de memória durante execução contínua por 30 minutos |
| Severidade (S) | 7 |
| Ocorrência (O) | 3 |
| Detecção (D) | 4 |
| RPN | 84 |
| Risco | MÉDIO |
| Ação Recomendada | Revisar gerenciamento de conexões e objetos no back-end e executar testes de memória com ferramentas de profiling |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 28 |
| Referência | RNF-008 |

---

## Responsável: Jair Ramos Santos

### Modo de Falha 26 – Workspace criado sem sujeito acompanhado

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
| Risco | MÉDIO |
| Ação Recomendada | Validação client-side e server-side do campo sujeito e flag is_subject obrigatória na criação |
| Responsável | Dev Full-stack |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 21 |
| Referência | HU-01, RN-001, RN-002 |

### Modo de Falha 27 – Exclusão física em vez de lógica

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
| Risco | MÉDIO |
| Ação Recomendada | Implementar soft-delete via UPDATE status=deleted mais deleted_at e proibir DELETE físico no repositório |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 24 |
| Referência | HU-07, RN-006, RN-007, RN-010 |

### Modo de Falha 28 – Dados LGPD não removidos completamente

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
| Risco | MÉDIO |
| Ação Recomendada | Implementar cascata de exclusão em todas as tabelas relacionadas ao usuário e confirmar remoção de todas as entidades |
| Responsável | Dev Back-end e DPO |
| Prazo | Sprint 4 |
| RPN Pós-Ação | 30 |
| Referência | HU-05, RN-011, RN-012 |

### Modo de Falha 29 – Admin exclui conta sem transferir administração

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
| Risco | MÉDIO |
| Ação Recomendada | Verificar role ADMIN e membros ativos antes de iniciar exclusão e exibir aviso e bloquear fluxo até transferência |
| Responsável | Dev Back-end |
| Prazo | Sprint 4 |
| RPN Pós-Ação | 24 |
| Referência | HU-05, RN-001, RN-012 |

### Modo de Falha 30 – Link de redefinição de senha reutilizado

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
| Risco | MÉDIO |
| Ação Recomendada | Armazenar token de redefinição com TTL de 1h e invalidar imediatamente após uso e invalidar todas as sessões ativas |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 24 |
| Referência | HU-10, RN-009 |

---

## Responsável: Derick Rangel Cordeiro de Oliveira

### Modo de Falha 31 – Edição por não-autor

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
| Risco | MÉDIO |
| Ação Recomendada | Verificação server-side do author_id vs usuário autenticado e retornar HTTP 403 e registrar tentativa no AuditLog |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 27 |
| Referência | HU-06, RN-008, RN-010 |

### Modo de Falha 32 – Edição apaga histórico sem indicação de alteração

| Campo | Descrição |
|-------|-----------|
| Função | Edição de Registro (HU-06) |
| Modo de Falha | Registro editado não exibe indicação visual de que foi alterado |
| Efeito | Membros não sabem que o conteúdo foi modificado e confiabilidade do histórico comprometida |
| Causa | Status edited não atualizado ou não exibido no card do histórico |
| Controle de Prevenção | RN-008 registra status edited e timestamp da alteração |
| Controle de Detecção | Testes visuais após edição de registro |
| Severidade (S) | 7 |
| Ocorrência (O) | 3 |
| Detecção (D) | 2 |
| RPN | 42 |
| Risco | BAIXO |
| Ação Recomendada | Exibir tag visual "editado" com data e hora da alteração no card do histórico após qualquer edição |
| Responsável | Dev Front-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 14 |
| Referência | HU-06, RN-008 |

### Modo de Falha 33 – Membro comum exclui registro alheio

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
| Risco | MÉDIO |
| Ação Recomendada | Verificação dupla server-side: author_id igual ao usuário autenticado OU role igual a ADMIN e retornar HTTP 403 |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 24 |
| Referência | HU-07, RN-007 |

### Modo de Falha 34 – Sem confirmação antes de excluir registro

| Campo | Descrição |
|-------|-----------|
| Função | Exclusão de Registro (HU-07) |
| Modo de Falha | Sistema exclui registro sem exibir modal de confirmação ao usuário |
| Efeito | Exclusão acidental de registros importantes do histórico de saúde |
| Causa | Modal de confirmação não implementado ou bypassado no front-end |
| Controle de Prevenção | Cenário 1 HU-07 prevê modal de confirmação antes da exclusão |
| Controle de Detecção | Testes funcionais do fluxo de exclusão |
| Severidade (S) | 7 |
| Ocorrência (O) | 3 |
| Detecção (D) | 2 |
| RPN | 42 |
| Risco | BAIXO |
| Ação Recomendada | Implementar modal de confirmação obrigatório antes de executar qualquer exclusão de registro |
| Responsável | Dev Front-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 14 |
| Referência | HU-07 |

### Modo de Falha 35 – Timestamp de criação manipulado pelo cliente

| Campo | Descrição |
|-------|-----------|
| Função | Registro de Entrada no Diário (HU-04) |
| Modo de Falha | Data e hora da entrada manipulada pelo cliente em vez de gerada pelo servidor |
| Efeito | Histórico com timestamps falsos comprometendo a rastreabilidade dos cuidados |
| Causa | Timestamp recebido do payload do cliente em vez de gerado pelo servidor |
| Controle de Prevenção | Cenário 3 HU-04 prevê timestamp gerado pelo servidor |
| Controle de Detecção | Testes de submissão com timestamps manipulados via Swagger |
| Severidade (S) | 8 |
| Ocorrência (O) | 3 |
| Detecção (D) | 4 |
| RPN | 96 |
| Risco | MÉDIO |
| Ação Recomendada | Gerar created_at exclusivamente no servidor no momento do salvamento e ignorar qualquer valor de data enviado pelo cliente |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 24 |
| Referência | HU-04, RN-010 |

---

## Responsável: Letícia Rodrigues de Souza

### Modo de Falha 36 – Sem bloqueio por força bruta

| Campo | Descrição |
|-------|-----------|
| Função | Autenticação de Usuário (HU-02) |
| Modo de Falha | Ausência de bloqueio após múltiplas tentativas de login incorretas |
| Efeito | Ataque de força bruta e comprometimento de contas de cuidadores |
| Causa | Lógica de bloqueio não implementada no back-end |
| Controle de Prevenção | Cenário 3 HU-02 prevê bloqueio do login por 30 min após 5 tentativas, com timer resetado a cada nova tentativa durante o bloqueio |
| Controle de Detecção | Testes manuais de tentativas repetidas |
| Severidade (S) | 8 |
| Ocorrência (O) | 4 |
| Detecção (D) | 4 |
| RPN | 128 |
| Risco | ALTO |
| Ação Recomendada | Implementar contador de tentativas falhas com bloqueio temporário do login por 30 min, resetando o timer a cada nova tentativa durante o bloqueio, e logar evento no AuditLog |
| Responsável | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pós-Ação | 32 |
| Referência | HU-02, RNF-003 |

### Modo de Falha 37 – Sujeito não visualiza próprias entradas destacadas

| Campo | Descrição |
|-------|-----------|
| Função | Registro como Sujeito (HU-11) |
| Modo de Falha | Entradas registradas pelo sujeito acompanhado não aparecem com indicação visual diferenciada |
| Efeito | Membros não identificam que a entrada partiu da perspectiva do próprio sujeito |
| Causa | Flag is_subject não verificada ao renderizar os cards do histórico |
| Controle de Prevenção | Cenário 1 HU-11 prevê borda dourada e indicação visual específica |
| Controle de Detecção | Testes visuais após registro pelo sujeito |
| Severidade (S) | 5 |
| Ocorrência (O) | 3 |
| Detecção (D) | 2 |
| RPN | 30 |
| Risco | BAIXO |
| Ação Recomendada | Verificar flag is_subject do autor ao renderizar cards e aplicar estilo visual diferenciado para entradas do sujeito |
| Responsável | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 10 |
| Referência | HU-11, RN-002 |

### Modo de Falha 38 – Workspace pessoal não identifica usuário como sujeito

| Campo | Descrição |
|-------|-----------|
| Função | Workspace Pessoal (HU-12) |
| Modo de Falha | Ao criar workspace pessoal o usuário não é registrado como sujeito acompanhado |
| Efeito | Workspace pessoal sem sujeito definido e funcionalidades de acompanhamento indisponíveis |
| Causa | Lógica de criação de workspace pessoal não ativa a flag is_subject automaticamente |
| Controle de Prevenção | Cenário 1 HU-12 prevê registro automático como sujeito |
| Controle de Detecção | Testes de criação de workspace pessoal com verificação no banco |
| Severidade (S) | 7 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 63 |
| Risco | MÉDIO |
| Ação Recomendada | Implementar lógica específica para workspace pessoal que ativa automaticamente a flag is_subject para o usuário criador |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 21 |
| Referência | HU-12, RN-002 |

### Modo de Falha 39 – Código de convite expirado aceito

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
| Risco | MÉDIO |
| Ação Recomendada | Verificar expires_at no servidor antes de qualquer inclusão e invalidar código após uso |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 24 |
| Referência | HU-03, RN-004, RN-005 |

### Modo de Falha 40 – Entrada com campos em branco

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
| Risco | MÉDIO |
| Ação Recomendada | Validação obrigatória no back-end independente do front-end e retornar HTTP 400 com detalhes |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 28 |
| Referência | HU-04, RN-013 |

---

## Responsável: Maria Sabrina Pinho dos Santos

### Modo de Falha 41 – Membro removido ainda acessa o workspace

| Campo | Descrição |
|-------|-----------|
| Função | Gestão de Membros (HU-01) |
| Modo de Falha | Membro removido do workspace ainda consegue acessar dados e registros |
| Efeito | Acesso indevido de ex-membro a dados de saúde privados |
| Causa | Token JWT ainda válido após remoção do membro sem invalidação imediata |
| Controle de Prevenção | WorkspaceGuard verifica pertencimento ativo ao workspace |
| Controle de Detecção | Testes de acesso com token de membro removido via Swagger |
| Severidade (S) | 9 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 81 |
| Risco | MÉDIO |
| Ação Recomendada | Verificar status de membro ativo em cada requisição e invalidar sessão imediatamente após remoção |
| Responsável | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 27 |
| Referência | HU-01, RN-001, RNF-002 |

### Modo de Falha 42 – Relatório PDF com registros deletados incluídos

| Campo | Descrição |
|-------|-----------|
| Função | Geração de Relatório PDF (HU-09) |
| Modo de Falha | PDF gerado inclui registros com status deleted |
| Efeito | Relatório com informações que foram excluídas do histórico comprometendo a precisão |
| Causa | Query de geração do PDF não filtra registros com status deleted |
| Controle de Prevenção | RN-006 registros deletados não aparecem para membros |
| Controle de Detecção | Testes de geração de PDF após exclusão de registros |
| Severidade (S) | 7 |
| Ocorrência (O) | 3 |
| Detecção (D) | 3 |
| RPN | 63 |
| Risco | MÉDIO |
| Ação Recomendada | Adicionar filtro WHERE status != deleted na query utilizada para gerar o relatório PDF |
| Responsável | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 21 |
| Referência | HU-09, RN-006 |

### Modo de Falha 43 – Escalabilidade insuficiente para 1000 usuários simultâneos

| Campo | Descrição |
|-------|-----------|
| Função | Escalabilidade (RNF-012) |
| Modo de Falha | Sistema perde desempenho com mais de 100 usuários simultâneos |
| Efeito | Lentidão generalizada e timeout de requisições afetando todos os usuários ativos |
| Causa | Arquitetura não preparada para escalonamento horizontal e ausência de pool de conexões |
| Controle de Prevenção | RNF-012 sistema deve suportar entre 100 e 1000 usuários simultâneos |
| Controle de Detecção | Testes de carga simulando 1000 acessos simultâneos |
| Severidade (S) | 7 |
| Ocorrência (O) | 4 |
| Detecção (D) | 4 |
| RPN | 112 |
| Risco | ALTO |
| Ação Recomendada | Implementar pool de conexões no banco de dados e configurar escalonamento horizontal dos containers Docker |
| Responsável | Dev DevOps |
| Prazo | Sprint 4 |
| RPN Pós-Ação | 42 |
| Referência | RNF-012 |

### Modo de Falha 44 – Notificação de erro de validação não exibida ao usuário

| Campo | Descrição |
|-------|-----------|
| Função | Usabilidade Geral (RNF-004) |
| Modo de Falha | Sistema rejeita requisição no back-end mas não exibe mensagem de erro no front-end |
| Efeito | Usuário não entende o motivo da falha e não consegue corrigir a ação |
| Causa | Front-end não trata corretamente os códigos de erro retornados pela API |
| Controle de Prevenção | Cenários de erro nas HUs especificam mensagens claras ao usuário |
| Controle de Detecção | Testes de usabilidade provocando erros de validação e observando feedback ao usuário |
| Severidade (S) | 6 |
| Ocorrência (O) | 4 |
| Detecção (D) | 3 |
| RPN | 72 |
| Risco | MÉDIO |
| Ação Recomendada | Implementar tratamento global de erros no front-end mapeando códigos HTTP para mensagens amigáveis ao usuário |
| Responsável | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pós-Ação | 24 |
| Referência | RNF-004 |

### Modo de Falha 45 – Backup automático não configurado

| Campo | Descrição |
|-------|-----------|
| Função | Confiabilidade dos Dados (RNF-005) |
| Modo de Falha | Sistema sem rotina de backup automático do banco de dados |
| Efeito | Perda total de dados em caso de falha grave no servidor sem possibilidade de recuperação |
| Causa | Backup automático não configurado na infraestrutura Docker |
| Controle de Prevenção | RNF-005 sistema não deve perder registros confirmados |
| Controle de Detecção | Auditoria da infraestrutura e verificação da existência de backups periódicos |
| Severidade (S) | 9 |
| Ocorrência (O) | 3 |
| Detecção (D) | 5 |
| RPN | 135 |
| Risco | ALTO |
| Ação Recomendada | Configurar rotina automática de backup do MariaDB com retenção mínima de 7 dias e testar restauração periodicamente |
| Responsável | Dev DevOps |
| Prazo | Sprint 2 |
| RPN Pós-Ação | 45 |
| Referência | RNF-005 |

---

## 4. Resumo Geral dos RPNs

| N | Responsável | Modo de Falha | S | O | D | RPN | Risco |
|---|-------------|---------------|---|---|---|-----|-------|
| 1 | Pedro | Token JWT não validado | 9 | 3 | 3 | 81 | MÉDIO |
| 2 | Pedro | Cadastro com e-mail duplicado | 7 | 4 | 3 | 84 | MÉDIO |
| 3 | Pedro | Senha fraca aceita | 7 | 5 | 4 | 140 | ALTO |
| 4 | Pedro | Sessão não encerrada após logout | 8 | 4 | 4 | 128 | ALTO |
| 5 | Pedro | Dados de perfil sem confirmação de senha | 7 | 3 | 4 | 84 | MÉDIO |
| 6 | Gabriel | author_id incorreto | 9 | 2 | 4 | 72 | MÉDIO |
| 7 | Gabriel | Categoria de entrada inválida | 6 | 3 | 3 | 54 | MÉDIO |
| 8 | Gabriel | Histórico exibe registros deletados | 7 | 3 | 2 | 42 | BAIXO |
| 9 | Gabriel | Filtro por categoria incorreto | 6 | 3 | 2 | 36 | BAIXO |
| 10 | Gabriel | AuditLog incompleto | 8 | 4 | 4 | 128 | ALTO |
| 11 | Anna | PDF com dados de workspace errado | 9 | 2 | 3 | 54 | MÉDIO |
| 12 | Anna | PDF bloqueia interface | 5 | 5 | 4 | 100 | ALTO |
| 13 | Anna | PDF gerado sem registros | 6 | 3 | 3 | 54 | MÉDIO |
| 14 | Anna | Convite gerado por não-admin | 8 | 3 | 3 | 72 | MÉDIO |
| 15 | Anna | Perda de dados Docker | 9 | 2 | 4 | 72 | MÉDIO |
| 16 | Ana | Desempenho acima de 150ms | 6 | 4 | 4 | 96 | MÉDIO |
| 17 | Ana | Incompatibilidade Firefox e Edge | 5 | 4 | 5 | 100 | ALTO |
| 18 | Ana | Interface não responsiva | 7 | 4 | 3 | 84 | MÉDIO |
| 19 | Ana | Mensagens de erro genéricas | 5 | 5 | 3 | 75 | MÉDIO |
| 20 | Ana | Carregamento inicial elevado | 5 | 4 | 3 | 60 | MÉDIO |
| 21 | Flavio | Acesso a workspace não autorizado | 9 | 3 | 3 | 81 | MÉDIO |
| 22 | Flavio | Dados de saúde expostos em logs | 8 | 3 | 5 | 120 | ALTO |
| 23 | Flavio | Transferência para usuário inválido | 8 | 2 | 3 | 48 | BAIXO |
| 24 | Flavio | Indisponibilidade acima do limite | 8 | 3 | 4 | 96 | MÉDIO |
| 25 | Flavio | Vazamento de memória | 7 | 3 | 4 | 84 | MÉDIO |
| 26 | Jair | Workspace sem sujeito | 7 | 3 | 3 | 63 | MÉDIO |
| 27 | Jair | Exclusão física em vez de lógica | 8 | 3 | 4 | 96 | MÉDIO |
| 28 | Jair | LGPD dados incompletos | 10 | 3 | 3 | 90 | MÉDIO |
| 29 | Jair | Admin sem transferência | 8 | 4 | 3 | 96 | MÉDIO |
| 30 | Jair | Link senha reutilizado | 8 | 3 | 3 | 72 | MÉDIO |
| 31 | Derick | Edição por não-autor | 9 | 3 | 3 | 81 | MÉDIO |
| 32 | Derick | Edição sem indicação visual | 7 | 3 | 2 | 42 | BAIXO |
| 33 | Derick | Membro exclui registro alheio | 8 | 3 | 3 | 72 | MÉDIO |
| 34 | Derick | Exclusão sem confirmação | 7 | 3 | 2 | 42 | BAIXO |
| 35 | Derick | Timestamp manipulado pelo cliente | 8 | 3 | 4 | 96 | MÉDIO |
| 36 | Letícia | Sem bloqueio por força bruta | 8 | 4 | 4 | 128 | ALTO |
| 37 | Letícia | Entradas do sujeito sem destaque visual | 5 | 3 | 2 | 30 | BAIXO |
| 38 | Letícia | Workspace pessoal sem flag is_subject | 7 | 3 | 3 | 63 | MÉDIO |
| 39 | Letícia | Código de convite expirado aceito | 8 | 3 | 3 | 72 | MÉDIO |
| 40 | Letícia | Entrada com campos em branco | 7 | 4 | 3 | 84 | MÉDIO |
| 41 | Maria Sabrina | Membro removido acessa workspace | 9 | 3 | 3 | 81 | MÉDIO |
| 42 | Maria Sabrina | PDF com registros deletados | 7 | 3 | 3 | 63 | MÉDIO |
| 43 | Maria Sabrina | Escalabilidade insuficiente | 7 | 4 | 4 | 112 | ALTO |
| 44 | Maria Sabrina | Erro de validação sem feedback | 6 | 4 | 3 | 72 | MÉDIO |
| 45 | Maria Sabrina | Backup automático não configurado | 9 | 3 | 5 | 135 | ALTO |

---

## 5. Matriz FMEA – Severidade x Ocorrência

![Matriz FMEA](https://raw.githubusercontent.com/Lolita0000/help-idosos/main/Matriz_FMEA.png)

---

## 6. Referências

- CARPINETTI, Luiz Cesar Ribeiro. Gestão da qualidade. São Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Lígia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Visão — Elo de Cuidado, v1.0, 19/03/2026, Grupo 10, UCB.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0 Entrega Final, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software — Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.