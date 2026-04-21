# FMEA – Analise dos Modos de Falha e seus Efeitos

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026
**Referencias:** CARPINETTI (2016); LOZADA; AFFONSO; PEZZATTO (2018)

---

## 1. Introducao

A FMEA (Failure Mode and Effects Analysis) e uma tecnica estruturada de gestao da qualidade utilizada para identificar, de forma proativa, os potenciais modos de falha de um sistema, seus efeitos e causas, permitindo priorizar acoes de prevencao e controle antes que as falhas ocorram (CARPINETTI, 2016).

Cada modo de falha e avaliado por tres indices numa escala de 1 a 10:

| Indice | Significado |
|--------|-------------|
| S – Severidade | Gravidade do efeito da falha para o usuario ou sistema |
| O – Ocorrencia | Probabilidade de a causa ocorrer |
| D – Deteccao | Capacidade dos controles atuais de detectar a falha antes que chegue ao usuario |

O RPN (Risk Priority Number) e calculado como RPN = S x O x D. Quanto maior o RPN, maior a prioridade de acao (LOZADA; AFFONSO; PEZZATTO, 2018).

---

## 2. Criterios de Classificacao do RPN

| Classificacao | Faixa de RPN | Acao |
|---------------|-------------|------|
| BAIXO | RPN menor que 50 | Monitorar |
| MEDIO | entre 50 e 99 | Planejar acao de melhoria |
| ALTO | entre 100 e 199 | Acao prioritaria no proximo sprint |
| CRITICO | RPN maior ou igual a 200 | Acao imediata obrigatoria |

---

## 3. Tabela FMEA

---

## Responsavel: Pedro Antônio Aires Coelho

### Modo de Falha 1 – Token JWT nao validado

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
| Acao Recomendada | Implementar middleware de validacao JWT em todas as rotas protegidas e configurar TTL do token |
| Responsavel | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 27 |
| Referencia | HU-02, RN-013, RNF-002, RNF-003 |

### Modo de Falha 2 – Cadastro com e-mail ja existente nao bloqueado

| Campo | Descricao |
|-------|-----------|
| Funcao | Cadastro de Usuario (HU-02) |
| Modo de Falha | Sistema permite cadastro com e-mail ja utilizado por outro usuario |
| Efeito | Duplicidade de contas e confusao no controle de acesso |
| Causa | Ausencia de verificacao de unicidade do e-mail antes de inserir no banco |
| Controle de Prevencao | Cenario 6 HU-02 preve bloqueio de e-mail duplicado |
| Controle de Deteccao | Testes de cadastro com e-mail ja existente |
| Severidade (S) | 7 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 3 |
| RPN | 84 |
| Risco | MEDIO |
| Acao Recomendada | Adicionar constraint UNIQUE no campo email do banco e validar no back-end antes de inserir |
| Responsavel | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 21 |
| Referencia | HU-02, RN-013 |

### Modo de Falha 3 – Senha fraca aceita no cadastro

| Campo | Descricao |
|-------|-----------|
| Funcao | Cadastro de Usuario (HU-02) |
| Modo de Falha | Sistema aceita senhas fracas sem criterios minimos de seguranca |
| Efeito | Contas vulneraveis a ataques de adivinhacao de senha |
| Causa | Ausencia de validacao de complexidade de senha no back-end |
| Controle de Prevencao | Indicador de forca de senha no front-end (Cenario 1 HU-02) |
| Controle de Deteccao | Testes de cadastro com senhas simples via Swagger |
| Severidade (S) | 7 |
| Ocorrencia (O) | 5 |
| Deteccao (D) | 4 |
| RPN | 140 |
| Risco | ALTO |
| Acao Recomendada | Implementar validacao de senha no back-end com criterios minimos de tamanho e complexidade |
| Responsavel | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 35 |
| Referencia | HU-02, RNF-003 |

### Modo de Falha 4 – Sessao nao encerrada apos logout

| Campo | Descricao |
|-------|-----------|
| Funcao | Autenticacao de Usuario (HU-02) |
| Modo de Falha | Token JWT permanece valido apos o usuario realizar logout |
| Efeito | Acesso nao autorizado por terceiros que capturarem o token apos o logout |
| Causa | Token nao invalidado no servidor apos logout pois JWT e stateless por padrao |
| Controle de Prevencao | Documentacao de arquitetura preve autenticacao JWT |
| Controle de Deteccao | Testes de uso de token apos logout via Swagger |
| Severidade (S) | 8 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 4 |
| RPN | 128 |
| Risco | ALTO |
| Acao Recomendada | Implementar lista de tokens invalidados (blacklist) ou usar refresh tokens de curta duracao |
| Responsavel | Dev Back-end |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 32 |
| Referencia | HU-02, RN-013, RNF-003 |

### Modo de Falha 5 – Dados de perfil atualizados sem confirmacao de senha

| Campo | Descricao |
|-------|-----------|
| Funcao | Perfil de Usuario (HU-02) |
| Modo de Falha | Usuario consegue alterar e-mail ou senha sem confirmar a senha atual |
| Efeito | Alteracao nao autorizada de dados de conta em caso de sessao aberta por terceiro |
| Causa | Ausencia de verificacao da senha atual antes de salvar alteracoes sensiveis |
| Controle de Prevencao | Tela de perfil com campos de edicao (ProfilePage) |
| Controle de Deteccao | Testes manuais de alteracao de dados sem confirmacao |
| Severidade (S) | 7 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 4 |
| RPN | 84 |
| Risco | MEDIO |
| Acao Recomendada | Exigir confirmacao da senha atual antes de salvar alteracoes de e-mail ou senha |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 28 |
| Referencia | HU-02, RNF-002 |

---

## Responsavel: Gabriel Eduardo Barbosa da Silva

### Modo de Falha 6 – author_id incorreto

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
| Acao Recomendada | Extrair author_id exclusivamente do contexto de autenticacao (claims do JWT) e proibir envio pelo cliente |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 18 |
| Referencia | HU-04, RN-010 |

### Modo de Falha 7 – Categoria de entrada nao validada

| Campo | Descricao |
|-------|-----------|
| Funcao | Registro de Entrada no Diario (HU-04) |
| Modo de Falha | Entrada registrada com categoria invalida ou nao prevista no sistema |
| Efeito | Historico com dados inconsistentes e dificuldade de filtragem por categoria |
| Causa | Ausencia de validacao do campo categoria no back-end |
| Controle de Prevencao | Cenario 4 HU-04 preve selecao de categoria por lista predefinida |
| Controle de Deteccao | Testes de submissao com categorias invalidas via Swagger |
| Severidade (S) | 6 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 54 |
| Risco | MEDIO |
| Acao Recomendada | Validar no back-end se o valor de categoria pertence ao enum predefinido e retornar HTTP 400 caso invalido |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 18 |
| Referencia | HU-04, RN-013 |

### Modo de Falha 8 – Historico exibe registros deletados

| Campo | Descricao |
|-------|-----------|
| Funcao | Visualizacao do Historico (HU-08) |
| Modo de Falha | Registros com status deleted aparecem no historico para os membros |
| Efeito | Confusao para os usuarios e exposicao de registros que deveriam estar ocultos |
| Causa | Ausencia de filtro de status na query de listagem do historico |
| Controle de Prevencao | RN-006 exclusao logica e Cenario 1 HU-08 |
| Controle de Deteccao | Testes de visualizacao apos exclusao de registros |
| Severidade (S) | 7 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 2 |
| RPN | 42 |
| Risco | BAIXO |
| Acao Recomendada | Adicionar filtro WHERE status != deleted em todas as queries de listagem do historico |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 14 |
| Referencia | HU-08, RN-006 |

### Modo de Falha 9 – Filtro por categoria nao funciona corretamente

| Campo | Descricao |
|-------|-----------|
| Funcao | Visualizacao do Historico (HU-08) |
| Modo de Falha | Filtro por categoria retorna registros de categorias erradas ou todos os registros |
| Efeito | Usuario nao consegue localizar informacoes especificas no historico |
| Causa | Logica de filtro implementada incorretamente na query ou no front-end |
| Controle de Prevencao | Cenario 3 HU-08 preve filtro por categoria |
| Controle de Deteccao | Testes de filtragem com cada categoria disponivel |
| Severidade (S) | 6 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 2 |
| RPN | 36 |
| Risco | BAIXO |
| Acao Recomendada | Implementar e testar a logica de filtro por categoria tanto no front-end quanto na query do back-end |
| Responsavel | Dev Full-stack |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 12 |
| Referencia | HU-08 |

### Modo de Falha 10 – AuditLog incompleto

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

---

## Responsavel: Anna Julia Curcio Marques

### Modo de Falha 11 – PDF com dados de workspace errado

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

### Modo de Falha 12 – PDF bloqueia a interface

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

### Modo de Falha 13 – PDF gerado sem registros do periodo

| Campo | Descricao |
|-------|-----------|
| Funcao | Geracao de Relatorio PDF (HU-09) |
| Modo de Falha | PDF gerado mesmo quando nao ha registros no periodo selecionado |
| Efeito | Relatorio em branco ou com dados vazios entregue ao profissional de saude |
| Causa | Ausencia de verificacao de existencia de registros antes de acionar o Typst |
| Controle de Prevencao | Cenario 2 HU-09 preve mensagem de ausencia de dados |
| Controle de Deteccao | Testes de geracao com workspace sem registros |
| Severidade (S) | 6 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 54 |
| Risco | MEDIO |
| Acao Recomendada | Verificar existencia de registros antes de acionar geracao e exibir mensagem informativa ao usuario |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 18 |
| Referencia | HU-09 |

### Modo de Falha 14 – Convite gerado por membro nao administrador

| Campo | Descricao |
|-------|-----------|
| Funcao | Gestao de Convites (HU-03) |
| Modo de Falha | Membro comum consegue gerar codigo de convite sem ser administrador |
| Efeito | Ingresso nao controlado de novos membros no workspace |
| Causa | Ausencia de verificacao de papel (role) no endpoint de geracao de convite |
| Controle de Prevencao | RN-001 apenas administrador gerencia membros e convites |
| Controle de Deteccao | Testes de geracao de convite com token de membro comum via Swagger |
| Severidade (S) | 8 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 72 |
| Risco | MEDIO |
| Acao Recomendada | Verificar role ADMIN no endpoint de geracao de convite e retornar HTTP 403 para membros comuns |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 24 |
| Referencia | HU-03, RN-001, RN-004 |

### Modo de Falha 15 – Perda de dados com reinicializacao Docker

| Campo | Descricao |
|-------|-----------|
| Funcao | Persistencia de Dados — Infraestrutura (RNF-005) |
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
| Acao Recomendada | Configurar volume Docker persistente no docker-compose.yml e validar mapeamento em testes de infraestrutura |
| Responsavel | Dev DevOps |
| Prazo | Sprint 1 |
| RPN Pos-Acao | 18 |
| Referencia | RNF-005, RNF-009 |

---

## Responsavel: Ana Luiza Rodrigues Machado

### Modo de Falha 16 – Tempo de resposta acima de 150 ms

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

### Modo de Falha 17 – Incompatibilidade com Firefox ou Edge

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

### Modo de Falha 18 – Interface nao responsiva em dispositivos moveis

| Campo | Descricao |
|-------|-----------|
| Funcao | Usabilidade (RNF-004) |
| Modo de Falha | Interface quebrada ou ilegivel em telas de dispositivos moveis |
| Efeito | Impossibilidade de uso por cuidadores que acessam pelo celular |
| Causa | Ausencia de design responsivo e falta de testes em resolucoes menores |
| Controle de Prevencao | RNF-004 interface acessivel e navegacao simplificada |
| Controle de Deteccao | Testes manuais em dispositivos moveis e emuladores |
| Severidade (S) | 7 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 3 |
| RPN | 84 |
| Risco | MEDIO |
| Acao Recomendada | Implementar design responsivo com CSS media queries e testar em diferentes resolucoes de tela |
| Responsavel | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 28 |
| Referencia | RNF-004, RNF-010 |

### Modo de Falha 19 – Mensagens de erro genericas sem orientacao ao usuario

| Campo | Descricao |
|-------|-----------|
| Funcao | Usabilidade (RNF-004) |
| Modo de Falha | Sistema exibe mensagens de erro genericas sem indicar o que o usuario deve fazer |
| Efeito | Confusao do usuario e abandono da tarefa e necessidade de suporte tecnico |
| Causa | Tratamento de erros no front-end sem personalizacao das mensagens |
| Controle de Prevencao | Cenarios de erro nas HUs especificam mensagens claras |
| Controle de Deteccao | Testes de usabilidade com usuarios reais |
| Severidade (S) | 5 |
| Ocorrencia (O) | 5 |
| Deteccao (D) | 3 |
| RPN | 75 |
| Risco | MEDIO |
| Acao Recomendada | Mapear todos os codigos de erro da API e exibir mensagens especificas e orientativas para cada situacao |
| Responsavel | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 25 |
| Referencia | RNF-004 |

### Modo de Falha 20 – Tempo de carregamento inicial elevado

| Campo | Descricao |
|-------|-----------|
| Funcao | Desempenho do Front-end (RNF-001) |
| Modo de Falha | Pagina inicial da SPA demora mais de 3 segundos para carregar |
| Efeito | Experiencia ruim no primeiro acesso e possivel abandono da plataforma |
| Causa | Bundle JavaScript nao otimizado e ausencia de lazy loading |
| Controle de Prevencao | Arquitetura SPA com React preve carregamento eficiente |
| Controle de Deteccao | Testes de performance com Lighthouse e Network do navegador |
| Severidade (S) | 5 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 3 |
| RPN | 60 |
| Risco | MEDIO |
| Acao Recomendada | Implementar code splitting e lazy loading nos componentes React e otimizar o bundle com tree shaking |
| Responsavel | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 20 |
| Referencia | RNF-001 |

---

## Responsavel: Flavio Oliveira Morais Leite

### Modo de Falha 21 – Membro acessa workspace do qual nao faz parte

| Campo | Descricao |
|-------|-----------|
| Funcao | Controle de Acesso (RNF-002) |
| Modo de Falha | Usuario autenticado consegue acessar dados de workspace do qual nao e membro |
| Efeito | Violacao de privacidade e acesso indevido a dados de saude de terceiros |
| Causa | Ausencia de verificacao de pertencimento ao workspace nos endpoints de dados |
| Controle de Prevencao | WorkspaceGuard verifica pertencimento antes de liberar acesso |
| Controle de Deteccao | Testes manuais de acesso com usuario nao membro via Swagger |
| Severidade (S) | 9 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 81 |
| Risco | MEDIO |
| Acao Recomendada | Implementar verificacao de pertencimento ao workspace em todos os endpoints que retornam dados do workspace |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 27 |
| Referencia | RNF-002, RN-013 |

### Modo de Falha 22 – Dados de saude expostos em logs do sistema

| Campo | Descricao |
|-------|-----------|
| Funcao | Seguranca dos Dados (RNF-002) |
| Modo de Falha | Informacoes sensiveis de saude registradas em logs de debug acessiveis |
| Efeito | Exposicao de dados de saude em logs do servidor e violacao de privacidade |
| Causa | Uso de logs de debug que imprimem payloads completos das requisicoes |
| Controle de Prevencao | Conformidade com LGPD e RNF-002 |
| Controle de Deteccao | Revisao de codigo e auditoria dos logs gerados em producao |
| Severidade (S) | 8 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 5 |
| RPN | 120 |
| Risco | ALTO |
| Acao Recomendada | Remover logs de debug com dados sensiveis e implementar politica de logging que omite campos de saude |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 40 |
| Referencia | RNF-002, RN-011 |

### Modo de Falha 23 – Transferencia de administracao para usuario invalido

| Campo | Descricao |
|-------|-----------|
| Funcao | Gestao de Membros (HU-01) |
| Modo de Falha | Administrador transfere o papel de admin para um usuario que nao e membro do workspace |
| Efeito | Workspace sem administrador valido e perda de controle de acesso |
| Causa | Ausencia de validacao de pertencimento do novo admin antes da transferencia |
| Controle de Prevencao | RN-001 cada workspace possui exatamente um administrador responsavel |
| Controle de Deteccao | Testes de transferencia com IDs de usuarios nao membros |
| Severidade (S) | 8 |
| Ocorrencia (O) | 2 |
| Deteccao (D) | 3 |
| RPN | 48 |
| Risco | BAIXO |
| Acao Recomendada | Validar que o novo administrador e membro ativo do workspace antes de concluir a transferencia |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 16 |
| Referencia | HU-01, RN-001 |

### Modo de Falha 24 – Indisponibilidade do sistema fora do limite de 99.98%

| Campo | Descricao |
|-------|-----------|
| Funcao | Disponibilidade do Sistema (RNF-011) |
| Modo de Falha | Sistema fica indisponivel por periodo superior ao limite de 1h45min por ano |
| Efeito | Cuidadores sem acesso ao historico em momentos criticos de atendimento |
| Causa | Ausencia de monitoramento e ausencia de estrategia de recuperacao de falhas |
| Controle de Prevencao | RNF-011 disponibilidade de 99.98% e infraestrutura Docker Compose |
| Controle de Deteccao | Monitoramento continuo de uptime do sistema |
| Severidade (S) | 8 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 4 |
| RPN | 96 |
| Risco | MEDIO |
| Acao Recomendada | Implementar monitoramento de uptime e configurar alertas de indisponibilidade e plano de recuperacao de falhas |
| Responsavel | Dev DevOps |
| Prazo | Sprint 4 |
| RPN Pos-Acao | 32 |
| Referencia | RNF-011 |

### Modo de Falha 25 – Vazamento de memoria durante uso continuo

| Campo | Descricao |
|-------|-----------|
| Funcao | Eficiencia de Recursos (RNF-008) |
| Modo de Falha | Sistema apresenta crescimento anormal de uso de memoria apos 30 minutos de uso continuo |
| Efeito | Degradacao progressiva de desempenho e possivel crash do servidor |
| Causa | Conexoes de banco de dados nao encerradas ou objetos nao liberados da memoria |
| Controle de Prevencao | RNF-008 sistema nao deve apresentar vazamentos de memoria |
| Controle de Deteccao | Monitoramento de uso de memoria durante execucao continua por 30 minutos |
| Severidade (S) | 7 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 4 |
| RPN | 84 |
| Risco | MEDIO |
| Acao Recomendada | Revisar gerenciamento de conexoes e objetos no back-end e executar testes de memoria com ferramentas de profiling |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 28 |
| Referencia | RNF-008 |

---

## Responsavel: Jair Ramos Santos

### Modo de Falha 26 – Workspace criado sem sujeito acompanhado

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

### Modo de Falha 27 – Exclusao fisica em vez de logica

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
| Acao Recomendada | Implementar soft-delete via UPDATE status=deleted mais deleted_at e proibir DELETE fisico no repositorio |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 24 |
| Referencia | HU-07, RN-006, RN-007, RN-010 |

### Modo de Falha 28 – Dados LGPD nao removidos completamente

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

### Modo de Falha 29 – Admin exclui conta sem transferir administracao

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

### Modo de Falha 30 – Link de redefinicao de senha reutilizado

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

## Responsavel: Derick Rangel Cordeiro de Oliveira

### Modo de Falha 31 – Edicao por nao-autor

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

### Modo de Falha 32 – Edicao apaga historico sem indicacao de alteracao

| Campo | Descricao |
|-------|-----------|
| Funcao | Edicao de Registro (HU-06) |
| Modo de Falha | Registro editado nao exibe indicacao visual de que foi alterado |
| Efeito | Membros nao sabem que o conteudo foi modificado e confiabilidade do historico comprometida |
| Causa | Status edited nao atualizado ou nao exibido no card do historico |
| Controle de Prevencao | RN-008 registra status edited e timestamp da alteracao |
| Controle de Deteccao | Testes visuais apos edicao de registro |
| Severidade (S) | 7 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 2 |
| RPN | 42 |
| Risco | BAIXO |
| Acao Recomendada | Exibir tag visual editado com data e hora da alteracao no card do historico apos qualquer edicao |
| Responsavel | Dev Front-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 14 |
| Referencia | HU-06, RN-008 |

### Modo de Falha 33 – Membro comum exclui registro alheio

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
| Acao Recomendada | Verificacao dupla server-side: author_id igual ao usuario autenticado OU role igual a ADMIN e retornar HTTP 403 |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 24 |
| Referencia | HU-07, RN-007 |

### Modo de Falha 34 – Sem confirmacao antes de excluir registro

| Campo | Descricao |
|-------|-----------|
| Funcao | Exclusao de Registro (HU-07) |
| Modo de Falha | Sistema exclui registro sem exibir modal de confirmacao ao usuario |
| Efeito | Exclusao acidental de registros importantes do historico de saude |
| Causa | Modal de confirmacao nao implementado ou bypassado no front-end |
| Controle de Prevencao | Cenario 1 HU-07 preve modal de confirmacao antes da exclusao |
| Controle de Deteccao | Testes funcionais do fluxo de exclusao |
| Severidade (S) | 7 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 2 |
| RPN | 42 |
| Risco | BAIXO |
| Acao Recomendada | Implementar modal de confirmacao obrigatorio antes de executar qualquer exclusao de registro |
| Responsavel | Dev Front-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 14 |
| Referencia | HU-07 |

### Modo de Falha 35 – Timestamp de criacao manipulado pelo cliente

| Campo | Descricao |
|-------|-----------|
| Funcao | Registro de Entrada no Diario (HU-04) |
| Modo de Falha | Data e hora da entrada manipulada pelo cliente em vez de gerada pelo servidor |
| Efeito | Historico com timestamps falsos comprometendo a rastreabilidade dos cuidados |
| Causa | Timestamp recebido do payload do cliente em vez de gerado pelo servidor |
| Controle de Prevencao | Cenario 3 HU-04 preve timestamp gerado pelo servidor |
| Controle de Deteccao | Testes de submissao com timestamps manipulados via Swagger |
| Severidade (S) | 8 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 4 |
| RPN | 96 |
| Risco | MEDIO |
| Acao Recomendada | Gerar created_at exclusivamente no servidor no momento do salvamento e ignorar qualquer valor de data enviado pelo cliente |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 24 |
| Referencia | HU-04, RN-010 |

---

## Responsavel: Leticia Rodrigues de Souza

### Modo de Falha 36 – Sem bloqueio por forca bruta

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

### Modo de Falha 37 – Sujeito nao visualiza proprias entradas destacadas

| Campo | Descricao |
|-------|-----------|
| Funcao | Registro como Sujeito (HU-11) |
| Modo de Falha | Entradas registradas pelo sujeito acompanhado nao aparecem com indicacao visual diferenciada |
| Efeito | Membros nao identificam que a entrada partiu da perspectiva do proprio sujeito |
| Causa | Flag is_subject nao verificada ao renderizar os cards do historico |
| Controle de Prevencao | Cenario 1 HU-11 preve borda dourada e indicacao visual especifica |
| Controle de Deteccao | Testes visuais apos registro pelo sujeito |
| Severidade (S) | 5 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 2 |
| RPN | 30 |
| Risco | BAIXO |
| Acao Recomendada | Verificar flag is_subject do autor ao renderizar cards e aplicar estilo visual diferenciado para entradas do sujeito |
| Responsavel | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 10 |
| Referencia | HU-11, RN-002 |

### Modo de Falha 38 – Workspace pessoal nao identifica usuario como sujeito

| Campo | Descricao |
|-------|-----------|
| Funcao | Workspace Pessoal (HU-12) |
| Modo de Falha | Ao criar workspace pessoal o usuario nao e registrado como sujeito acompanhado |
| Efeito | Workspace pessoal sem sujeito definido e funcionalidades de acompanhamento indisponiveis |
| Causa | Logica de criacao de workspace pessoal nao ativa a flag is_subject automaticamente |
| Controle de Prevencao | Cenario 1 HU-12 preve registro automatico como sujeito |
| Controle de Deteccao | Testes de criacao de workspace pessoal com verificacao no banco |
| Severidade (S) | 7 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 63 |
| Risco | MEDIO |
| Acao Recomendada | Implementar logica especifica para workspace pessoal que ativa automaticamente a flag is_subject para o usuario criador |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 21 |
| Referencia | HU-12, RN-002 |

### Modo de Falha 39 – Codigo de convite expirado aceito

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
| Acao Recomendada | Verificar expires_at no servidor antes de qualquer inclusao e invalidar codigo apos uso |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 24 |
| Referencia | HU-03, RN-004, RN-005 |

### Modo de Falha 40 – Entrada com campos em branco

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

---

## Responsavel: Maria Sabrina Pinho dos Santos

### Modo de Falha 41 – Membro removido ainda acessa o workspace

| Campo | Descricao |
|-------|-----------|
| Funcao | Gestao de Membros (HU-01) |
| Modo de Falha | Membro removido do workspace ainda consegue acessar dados e registros |
| Efeito | Acesso indevido de ex-membro a dados de saude privados |
| Causa | Token JWT ainda valido apos remocao do membro sem invalidacao imediata |
| Controle de Prevencao | WorkspaceGuard verifica pertencimento ativo ao workspace |
| Controle de Deteccao | Testes de acesso com token de membro removido via Swagger |
| Severidade (S) | 9 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 81 |
| Risco | MEDIO |
| Acao Recomendada | Verificar status de membro ativo em cada requisicao e invalidar sessao imediatamente apos remocao |
| Responsavel | Dev Back-end |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 27 |
| Referencia | HU-01, RN-001, RNF-002 |

### Modo de Falha 42 – Relatorio PDF com registros deletados incluidos

| Campo | Descricao |
|-------|-----------|
| Funcao | Geracao de Relatorio PDF (HU-09) |
| Modo de Falha | PDF gerado inclui registros com status deleted |
| Efeito | Relatorio com informacoes que foram excluidas do historico comprometendo a precisao |
| Causa | Query de geracao do PDF nao filtra registros com status deleted |
| Controle de Prevencao | RN-006 registros deletados nao aparecem para membros |
| Controle de Deteccao | Testes de geracao de PDF apos exclusao de registros |
| Severidade (S) | 7 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 3 |
| RPN | 63 |
| Risco | MEDIO |
| Acao Recomendada | Adicionar filtro WHERE status != deleted na query utilizada para gerar o relatorio PDF |
| Responsavel | Dev Back-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 21 |
| Referencia | HU-09, RN-006 |

### Modo de Falha 43 – Escalabilidade insuficiente para 1000 usuarios simultaneos

| Campo | Descricao |
|-------|-----------|
| Funcao | Escalabilidade (RNF-012) |
| Modo de Falha | Sistema perde desempenho com mais de 100 usuarios simultaneos |
| Efeito | Lentidao generalizada e timeout de requisicoes afetando todos os usuarios ativos |
| Causa | Arquitetura nao preparada para escalonamento horizontal e ausencia de pool de conexoes |
| Controle de Prevencao | RNF-012 sistema deve suportar entre 100 e 1000 usuarios simultaneos |
| Controle de Deteccao | Testes de carga simulando 1000 acessos simultaneos |
| Severidade (S) | 7 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 4 |
| RPN | 112 |
| Risco | ALTO |
| Acao Recomendada | Implementar pool de conexoes no banco de dados e configurar escalonamento horizontal dos containers Docker |
| Responsavel | Dev DevOps |
| Prazo | Sprint 4 |
| RPN Pos-Acao | 42 |
| Referencia | RNF-012 |

### Modo de Falha 44 – Notificacao de erro de validacao nao exibida ao usuario

| Campo | Descricao |
|-------|-----------|
| Funcao | Usabilidade Geral (RNF-004) |
| Modo de Falha | Sistema rejeita requisicao no back-end mas nao exibe mensagem de erro no front-end |
| Efeito | Usuario nao entende o motivo da falha e nao consegue corrigir a acao |
| Causa | Front-end nao trata corretamente os codigos de erro retornados pela API |
| Controle de Prevencao | Cenarios de erro nas HUs especificam mensagens claras ao usuario |
| Controle de Deteccao | Testes de usabilidade provocando erros de validacao e observando feedback ao usuario |
| Severidade (S) | 6 |
| Ocorrencia (O) | 4 |
| Deteccao (D) | 3 |
| RPN | 72 |
| Risco | MEDIO |
| Acao Recomendada | Implementar tratamento global de erros no front-end mapeando codigos HTTP para mensagens amigaveis ao usuario |
| Responsavel | Dev Front-end |
| Prazo | Sprint 3 |
| RPN Pos-Acao | 24 |
| Referencia | RNF-004 |

### Modo de Falha 45 – Backup automatico nao configurado

| Campo | Descricao |
|-------|-----------|
| Funcao | Confiabilidade dos Dados (RNF-005) |
| Modo de Falha | Sistema sem rotina de backup automatico do banco de dados |
| Efeito | Perda total de dados em caso de falha grave no servidor sem possibilidade de recuperacao |
| Causa | Backup automatico nao configurado na infraestrutura Docker |
| Controle de Prevencao | RNF-005 sistema nao deve perder registros confirmados |
| Controle de Deteccao | Auditoria da infraestrutura e verificacao da existencia de backups periodicos |
| Severidade (S) | 9 |
| Ocorrencia (O) | 3 |
| Deteccao (D) | 5 |
| RPN | 135 |
| Risco | ALTO |
| Acao Recomendada | Configurar rotina automatica de backup do MariaDB com retencao minima de 7 dias e testar restauracao periodicamente |
| Responsavel | Dev DevOps |
| Prazo | Sprint 2 |
| RPN Pos-Acao | 45 |
| Referencia | RNF-005 |

---

## 4. Resumo Geral dos RPNs

| N | Responsavel | Modo de Falha | S | O | D | RPN | Risco |
|---|-------------|---------------|---|---|---|-----|-------|
| 1 | Pedro | Token JWT nao validado | 9 | 3 | 3 | 81 | MEDIO |
| 2 | Pedro | Cadastro com e-mail duplicado | 7 | 4 | 3 | 84 | MEDIO |
| 3 | Pedro | Senha fraca aceita | 7 | 5 | 4 | 140 | ALTO |
| 4 | Pedro | Sessao nao encerrada apos logout | 8 | 4 | 4 | 128 | ALTO |
| 5 | Pedro | Dados de perfil sem confirmacao de senha | 7 | 3 | 4 | 84 | MEDIO |
| 6 | Gabriel | author_id incorreto | 9 | 2 | 4 | 72 | MEDIO |
| 7 | Gabriel | Categoria de entrada invalida | 6 | 3 | 3 | 54 | MEDIO |
| 8 | Gabriel | Historico exibe registros deletados | 7 | 3 | 2 | 42 | BAIXO |
| 9 | Gabriel | Filtro por categoria incorreto | 6 | 3 | 2 | 36 | BAIXO |
| 10 | Gabriel | AuditLog incompleto | 8 | 4 | 4 | 128 | ALTO |
| 11 | Anna | PDF com dados de workspace errado | 9 | 2 | 3 | 54 | MEDIO |
| 12 | Anna | PDF bloqueia interface | 5 | 5 | 4 | 100 | ALTO |
| 13 | Anna | PDF gerado sem registros | 6 | 3 | 3 | 54 | MEDIO |
| 14 | Anna | Convite gerado por nao-admin | 8 | 3 | 3 | 72 | MEDIO |
| 15 | Anna | Perda de dados Docker | 9 | 2 | 4 | 72 | MEDIO |
| 16 | Ana | Desempenho acima de 150ms | 6 | 4 | 4 | 96 | MEDIO |
| 17 | Ana | Incompatibilidade Firefox e Edge | 5 | 4 | 5 | 100 | ALTO |
| 18 | Ana | Interface nao responsiva | 7 | 4 | 3 | 84 | MEDIO |
| 19 | Ana | Mensagens de erro genericas | 5 | 5 | 3 | 75 | MEDIO |
| 20 | Ana | Carregamento inicial elevado | 5 | 4 | 3 | 60 | MEDIO |
| 21 | Flavio | Acesso a workspace nao autorizado | 9 | 3 | 3 | 81 | MEDIO |
| 22 | Flavio | Dados de saude expostos em logs | 8 | 3 | 5 | 120 | ALTO |
| 23 | Flavio | Transferencia para usuario invalido | 8 | 2 | 3 | 48 | BAIXO |
| 24 | Flavio | Indisponibilidade acima do limite | 8 | 3 | 4 | 96 | MEDIO |
| 25 | Flavio | Vazamento de memoria | 7 | 3 | 4 | 84 | MEDIO |
| 26 | Jair | Workspace sem sujeito | 7 | 3 | 3 | 63 | MEDIO |
| 27 | Jair | Exclusao fisica em vez de logica | 8 | 3 | 4 | 96 | MEDIO |
| 28 | Jair | LGPD dados incompletos | 10 | 3 | 3 | 90 | MEDIO |
| 29 | Jair | Admin sem transferencia | 8 | 4 | 3 | 96 | MEDIO |
| 30 | Jair | Link senha reutilizado | 8 | 3 | 3 | 72 | MEDIO |
| 31 | Derick | Edicao por nao-autor | 9 | 3 | 3 | 81 | MEDIO |
| 32 | Derick | Edicao sem indicacao visual | 7 | 3 | 2 | 42 | BAIXO |
| 33 | Derick | Membro exclui registro alheio | 8 | 3 | 3 | 72 | MEDIO |
| 34 | Derick | Exclusao sem confirmacao | 7 | 3 | 2 | 42 | BAIXO |
| 35 | Derick | Timestamp manipulado pelo cliente | 8 | 3 | 4 | 96 | MEDIO |
| 36 | Leticia | Sem bloqueio por forca bruta | 8 | 4 | 4 | 128 | ALTO |
| 37 | Leticia | Entradas do sujeito sem destaque visual | 5 | 3 | 2 | 30 | BAIXO |
| 38 | Leticia | Workspace pessoal sem flag is_subject | 7 | 3 | 3 | 63 | MEDIO |
| 39 | Leticia | Codigo de convite expirado aceito | 8 | 3 | 3 | 72 | MEDIO |
| 40 | Leticia | Entrada com campos em branco | 7 | 4 | 3 | 84 | MEDIO |
| 41 | Maria Sabrina | Membro removido acessa workspace | 9 | 3 | 3 | 81 | MEDIO |
| 42 | Maria Sabrina | PDF com registros deletados | 7 | 3 | 3 | 63 | MEDIO |
| 43 | Maria Sabrina | Escalabilidade insuficiente | 7 | 4 | 4 | 112 | ALTO |
| 44 | Maria Sabrina | Erro de validacao sem feedback | 6 | 4 | 3 | 72 | MEDIO |
| 45 | Maria Sabrina | Backup automatico nao configurado | 9 | 3 | 5 | 135 | ALTO |

---

## 5. Matriz FMEA – Severidade x Ocorrencia

![Matriz FMEA](https://raw.githubusercontent.com/Lolita0000/help-idosos/main/Matriz_FMEA.png)

---

## 6. Referencias

- CARPINETTI, Luiz Cesar Ribeiro. Gestao da qualidade. Sao Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Visao — Elo de Cuidado, v1.0, 19/03/2026, Grupo 10, UCB.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0 Entrega Final, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software — Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.
