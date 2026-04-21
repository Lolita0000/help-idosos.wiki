# Controle de Risco

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026

---

## 1. Introdução

Esta página descreve as ações de controle baseadas em testes definidas a partir da análise FMEA do sistema Elo de Cuidado. Cada ação está vinculada ao modo de falha que controla e inclui uma descrição do teste a ser executado para verificar se a falha foi prevenida ou detectada.

---

## 2. Ações de Controle por Teste

### CT-01 — Teste de Validação do Token JWT

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar acessar rotas protegidas do sistema sem token de autenticação ou com token expirado. Verificar se o sistema retorna erro HTTP 401 e bloqueia o acesso. |
| Tipo de Teste | Teste de segurança manual via Swagger e navegador |
| Critério de Aceitação | 100% das rotas protegidas devem retornar HTTP 401 quando acessadas sem token válido |
| Referência ao Modo de Falha | Modo de Falha 1 — Token JWT não validado (RPN=81) |

---

### CT-02 — Teste de Bloqueio por Força Bruta

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Realizar 5 tentativas consecutivas de login com senha incorreta e verificar se a conta é bloqueada por 15 minutos. Após o bloqueio, tentar novamente e verificar se o sistema impede o acesso. |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Conta bloqueada após 5 tentativas incorretas e desbloqueada automaticamente após 15 minutos |
| Referência ao Modo de Falha | Modo de Falha 2 — Sem bloqueio por força bruta (RPN=128) |

---

### CT-03 — Teste de Criação de Workspace sem Sujeito

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar criar um workspace sem preencher o campo do sujeito acompanhado. Verificar se o sistema impede a criação e exibe mensagem de erro indicando o campo obrigatório. |
| Tipo de Teste | Teste funcional de validação de formulário |
| Critério de Aceitação | Sistema impede a criação e destaca o campo obrigatório com mensagem de erro |
| Referência ao Modo de Falha | Modo de Falha 3 — Workspace sem sujeito acompanhado (RPN=63) |

---

### CT-04 — Teste de Código de Convite Expirado

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Gerar um código de convite e aguardar 24 horas (ou manipular a data de expiração no banco de dados). Tentar usar o código expirado e verificar se o sistema recusa o ingresso com mensagem de erro adequada. |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Sistema rejeita código expirado e exibe mensagem informando que o prazo venceu |
| Referência ao Modo de Falha | Modo de Falha 4 — Código de convite expirado aceito (RPN=72) |

---

### CT-05 — Teste de Entrada com Campos Obrigatórios em Branco

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar registrar uma entrada no diário sem preencher os campos obrigatórios (título e descrição). Verificar se o sistema bloqueia o envio tanto no front-end quanto no back-end, retornando HTTP 400. |
| Tipo de Teste | Teste funcional de validação — front-end e back-end via Swagger |
| Critério de Aceitação | Sistema bloqueia o registro em ambas as camadas e retorna mensagem de erro com os campos pendentes |
| Referência ao Modo de Falha | Modo de Falha 5 — Entrada com campos em branco (RPN=84) |

---

### CT-06 — Teste de Autoria do Registro

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Registrar uma entrada autenticado como usuário A e verificar no banco de dados se o author_id salvo corresponde ao ID do usuário A. Tentar enviar uma requisição forjada com author_id de outro usuário e verificar se o sistema ignora o valor enviado. |
| Tipo de Teste | Teste de integridade de dados via Swagger |
| Critério de Aceitação | O author_id salvo deve sempre corresponder ao usuário autenticado pelo token JWT, independente do que foi enviado no corpo da requisição |
| Referência ao Modo de Falha | Modo de Falha 6 — author_id incorreto (RPN=72) |

---

### CT-07 — Teste de Edição por Não-Autor

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como usuário B e tentar editar um registro criado pelo usuário A, enviando requisição de edição via Swagger com o token de B. Verificar se o sistema retorna HTTP 403 e mantém o registro original intacto. |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Sistema retorna HTTP 403 e nenhuma alteração é realizada no registro |
| Referência ao Modo de Falha | Modo de Falha 7 — Edição por não-autor (RPN=81) |

---

### CT-08 — Teste de Exclusão Lógica de Registros

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Excluir um registro pelo sistema e verificar diretamente no banco de dados se o registro recebeu status igual a deleted e o campo deleted_at foi preenchido. Verificar que nenhuma linha foi removida fisicamente da tabela. |
| Tipo de Teste | Teste de integridade de banco de dados |
| Critério de Aceitação | Registro permanece na tabela com status deleted e timestamp de exclusão preenchido |
| Referência ao Modo de Falha | Modo de Falha 8 — Exclusão física em vez de lógica (RPN=96) |

---

### CT-09 — Teste de Exclusão por Membro sem Permissão

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como membro comum e tentar excluir um registro de outro membro via Swagger. Verificar se o sistema retorna HTTP 403 e o registro permanece no histórico. |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Sistema retorna HTTP 403 e o registro não é alterado |
| Referência ao Modo de Falha | Modo de Falha 9 — Membro comum exclui registro alheio (RPN=72) |

---

### CT-10 — Teste de Registro no AuditLog

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Executar ações sensíveis no sistema: editar um registro, excluir um registro e remover um membro. Após cada ação, verificar diretamente na tabela AuditLog se o registro foi criado com as informações corretas de usuário, ação, entidade afetada e timestamp. |
| Tipo de Teste | Teste de auditoria com verificação direta no banco |
| Critério de Aceitação | 100% das ações sensíveis devem gerar um registro correspondente na tabela AuditLog |
| Referência ao Modo de Falha | Modo de Falha 10 — AuditLog incompleto (RPN=128) |

---

### CT-11 — Teste de Geração de PDF com Dados do Workspace Correto

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como membro do workspace A e tentar gerar um relatório PDF com o ID do workspace B via Swagger. Verificar se o sistema rejeita a requisição e retorna erro de acesso negado. |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Sistema retorna erro e nenhum PDF é gerado com dados de workspace não autorizado |
| Referência ao Modo de Falha | Modo de Falha 11 — PDF com dados de workspace errado (RPN=54) |

---

### CT-12 — Teste de Geração Assíncrona de PDF

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Solicitar a geração de um relatório PDF com grande volume de registros e verificar se a interface permanece responsiva durante o processamento, exibindo indicador de carregamento. Verificar que o download é iniciado automaticamente em até 10 segundos. |
| Tipo de Teste | Teste de desempenho e usabilidade |
| Critério de Aceitação | Interface não trava durante a geração e o PDF é disponibilizado em até 10 segundos |
| Referência ao Modo de Falha | Modo de Falha 12 — PDF bloqueia a interface (RPN=100) |

---

### CT-13 — Teste de Exclusão Completa de Dados (LGPD)

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Solicitar a exclusão completa de uma conta de usuário e verificar no banco de dados se todos os dados relacionados foram removidos: conta, vínculos com workspaces, entradas do diário de autoria e registros de auditoria vinculados ao usuário. |
| Tipo de Teste | Teste de conformidade LGPD com verificação no banco |
| Critério de Aceitação | Nenhum dado pessoal do usuário deve permanecer no banco após a exclusão |
| Referência ao Modo de Falha | Modo de Falha 13 — LGPD dados incompletos (RPN=90) |

---

### CT-14 — Teste de Bloqueio de Exclusão para Administrador com Membros Ativos

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como administrador de um workspace com membros ativos e iniciar o fluxo de exclusão de conta. Verificar se o sistema bloqueia o processo e exibe aviso solicitando a transferência da administração antes de prosseguir. |
| Tipo de Teste | Teste funcional de fluxo de exclusão |
| Critério de Aceitação | Sistema impede a exclusão e exibe o aviso com opção de transferir a administração |
| Referência ao Modo de Falha | Modo de Falha 14 — Admin sem transferência (RPN=96) |

---

### CT-15 — Teste de Persistência de Dados após Reinicialização Docker

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Registrar dados no sistema e reinicializar os containers Docker. Após a reinicialização, verificar se todos os dados registrados anteriormente permanecem disponíveis no sistema. |
| Tipo de Teste | Teste de infraestrutura e confiabilidade |
| Critério de Aceitação | Todos os dados registrados antes da reinicialização devem estar disponíveis após o reinício dos containers |
| Referência ao Modo de Falha | Modo de Falha 15 — Perda de dados com reinicialização Docker (RPN=72) |

---

### CT-16 — Teste de Desempenho das Operações Principais

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Executar as operações principais do sistema (login, registro de entrada e visualização do histórico) e medir o tempo de resposta via aba Network do navegador e via Swagger. Realizar os testes com até 100 usuários simultâneos. |
| Tipo de Teste | Teste de desempenho |
| Critério de Aceitação | Pelo menos 90% das requisições devem ter tempo de resposta igual ou inferior a 150 ms |
| Referência ao Modo de Falha | Modo de Falha 16 — Desempenho acima de 150ms (RPN=96) |

---

### CT-17 — Teste de Compatibilidade entre Navegadores

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Executar as funcionalidades principais do sistema nos navegadores Google Chrome, Microsoft Edge e Mozilla Firefox. Verificar se todas as telas renderizam corretamente e todas as ações funcionam sem erros em cada um dos navegadores. |
| Tipo de Teste | Teste de compatibilidade manual cross-browser |
| Critério de Aceitação | Todas as funcionalidades principais operam sem erros nos três navegadores testados |
| Referência ao Modo de Falha | Modo de Falha 17 — Incompatibilidade com Firefox ou Edge (RPN=100) |

---

### CT-18 — Teste de Link de Redefinição de Senha

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Gerar um link de redefinição de senha, utilizá-lo uma vez para redefinir a senha e tentar utilizá-lo novamente. Verificar se o sistema rejeita o segundo uso. Em seguida, gerar um novo link, aguardar 1 hora (ou manipular o TTL) e verificar se o link expirado é rejeitado. |
| Tipo de Teste | Teste de segurança funcional |
| Critério de Aceitação | Link de redefinição deve ser válido por apenas 1 hora e para um único uso |
| Referência ao Modo de Falha | Modo de Falha 18 — Link de senha reutilizado (RPN=72) |

---

## 3. Resumo das Ações de Controle

| Código | Teste | Modo de Falha Controlado | RPN |
|--------|-------|--------------------------|-----|
| CT-01 | Validação do Token JWT | 1 — Token JWT não validado | 81 |
| CT-02 | Bloqueio por força bruta | 2 — Sem bloqueio força bruta | 128 |
| CT-03 | Workspace sem sujeito | 3 — Workspace sem sujeito | 63 |
| CT-04 | Código de convite expirado | 4 — Convite expirado aceito | 72 |
| CT-05 | Campos obrigatórios em branco | 5 — Entrada campos em branco | 84 |
| CT-06 | Autoria do registro | 6 — author_id incorreto | 72 |
| CT-07 | Edição por não-autor | 7 — Edição por não-autor | 81 |
| CT-08 | Exclusão lógica de registros | 8 — Exclusão física | 96 |
| CT-09 | Exclusão por membro sem permissão | 9 — Membro exclui alheio | 72 |
| CT-10 | Registro no AuditLog | 10 — AuditLog incompleto | 128 |
| CT-11 | PDF com dados corretos | 11 — PDF dados errados | 54 |
| CT-12 | Geração assíncrona de PDF | 12 — PDF bloqueia interface | 100 |
| CT-13 | Exclusão completa LGPD | 13 — LGPD incompleta | 90 |
| CT-14 | Bloqueio para admin com membros | 14 — Admin sem transferência | 96 |
| CT-15 | Persistência após reinicialização | 15 — Perda dados Docker | 72 |
| CT-16 | Desempenho das operações | 16 — Desempenho > 150ms | 96 |
| CT-17 | Compatibilidade de navegadores | 17 — Incompat. navegadores | 100 |
| CT-18 | Link de redefinição de senha | 18 — Link senha reutilizado | 72 |

---

## 4. Referencias

- CARPINETTI, Luiz Cesar Ribeiro. Gestao da qualidade. Sao Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software — Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.
