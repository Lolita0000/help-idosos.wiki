# Controle de Risco

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026 

---

## 1. Introdução

Esta página descreve as ações de controle baseadas em testes definidas a partir da análise FMEA do sistema Elo de Cuidado. Cada ação está vinculada ao modo de falha que controla e inclui uma descrição do teste a ser executado para verificar se a falha foi prevenida ou detectada.

---

## 2. Ações de Controle por Teste

---

## Responsável: Pedro Antônio Aires Coelho.

### CT-01 – Teste de Validação do Token JWT

| Campo | Descrição |
|-------|----------|
| Descrição do Teste | Tentar acessar rotas protegidas do sistema sem token de autenticação ou com token expirado e verificar se o sistema retorna erro HTTP 401 e bloqueia o acesso |
| Tipo de Teste | Teste de segurança manual via Swagger e navegador. |
| Critério de Aceitação | 100% das rotas protegidas devem retornar HTTP 401 quando acessadas sem token válido. |
| Referência ao Modo de Falha | Modo de Falha 1 — Token JWT não validado (RPN=81). |

### CT-02 – Teste de Cadastro com E-mail Duplicado

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar cadastrar um novo usuário com um e-mail já existente no banco e verificar se o sistema bloqueia o cadastro e exibe mensagem de erro informando que o e-mail já está em uso |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Sistema impede cadastro duplicado e exibe mensagem de erro clara ao usuário |
| Referência ao Modo de Falha | Modo de Falha 2 — Cadastro com e-mail duplicado (RPN=84) |

### CT-03 – Teste de Senha Fraca no Cadastro

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar cadastrar usuário com senhas simples como 123456 e abc e verificar se o sistema bloqueia o cadastro e exige critérios mínimos de complexidade |
| Tipo de Teste | Teste funcional via Swagger e front-end |
| Critério de Aceitação | Sistema rejeita senhas que não atendam aos critérios mínimos definidos |
| Referência ao Modo de Falha | Modo de Falha 3 — Senha fraca aceita (RPN=140) |

### CT-04 – Teste de Token Após Logout

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Realizar logout no sistema e em seguida usar o token JWT capturado antes do logout para tentar acessar rotas protegidas via Swagger e verificar se o acesso é bloqueado |
| Tipo de Teste | Teste de segurança via Swagger |
| Critério de Aceitação | Token deve ser inválido imediatamente após o logout e retornar HTTP 401 |
| Referência ao Modo de Falha | Modo de Falha 4 — Sessão não encerrada após logout (RPN=128) |

### CT-05 – Teste de Alteração de Dados sem Confirmação de Senha

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar alterar e-mail ou senha do usuário sem informar a senha atual e verificar se o sistema bloqueia a operação e solicita confirmação da senha |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Sistema exige confirmação da senha atual antes de salvar qualquer alteração de dados sensíveis |
| Referência ao Modo de Falha | Modo de Falha 5 — Dados de perfil sem confirmação de senha (RPN=84) |

---

## Responsável: Gabriel Eduardo Barbosa da Silva

### CT-06 – Teste de Autoria do Registro

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Registrar uma entrada autenticado como usuário A e verificar no banco de dados se o author_id salvo corresponde ao ID do usuário A. Tentar enviar requisição forjada com author_id de outro usuário e verificar se o sistema ignora o valor enviado |
| Tipo de Teste | Teste de integridade de dados via Swagger |
| Critério de Aceitação | O author_id salvo deve sempre corresponder ao usuário autenticado pelo token JWT independente do que foi enviado no corpo da requisição |
| Referência ao Modo de Falha | Modo de Falha 6 — author_id incorreto (RPN=72) |

### CT-07 – Teste de Categoria Inválida na Entrada

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Enviar requisição de criação de entrada via Swagger com valor de categoria fora do enum predefinido e verificar se o sistema retorna HTTP 400 e rejeita o registro |
| Tipo de Teste | Teste funcional via Swagger |
| Critério de Aceitação | Sistema rejeita categorias inválidas e retorna mensagem de erro indicando os valores aceitos |
| Referência ao Modo de Falha | Modo de Falha 7 — Categoria de entrada inválida (RPN=54) |

### CT-08 – Teste de Exibição de Registros Deletados no Histórico

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Excluir um registro e verificar se ele desaparece do histórico exibido aos membros. Verificar diretamente no banco que o registro permanece com status deleted mas não aparece na listagem |
| Tipo de Teste | Teste funcional com verificação no banco |
| Critério de Aceitação | Registros com status deleted não devem aparecer no histórico para nenhum membro |
| Referência ao Modo de Falha | Modo de Falha 8 — Histórico exibe registros deletados (RPN=42) |

### CT-09 – Teste de Filtro por Categoria

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Aplicar filtro por cada categoria disponível no histórico e verificar se apenas registros da categoria selecionada são exibidos e o contador é atualizado corretamente |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Filtro por categoria exibe apenas registros correspondentes sem misturar outras categorias |
| Referência ao Modo de Falha | Modo de Falha 9 — Filtro por categoria incorreto (RPN=36) |

### CT-10 – Teste de Registro no AuditLog

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Executar ações sensíveis no sistema como editar um registro, excluir um registro e remover um membro. Após cada ação verificar diretamente na tabela AuditLog se o registro foi criado com as informações corretas de usuário, ação, entidade afetada e timestamp |
| Tipo de Teste | Teste de auditoria com verificação direta no banco |
| Critério de Aceitação | 100% das ações sensíveis devem gerar um registro correspondente na tabela AuditLog |
| Referência ao Modo de Falha | Modo de Falha 10 — AuditLog incompleto (RPN=128) |

---

## Responsável: Anna Julia Curcio Marques

### CT-11 – Teste de PDF com Dados do Workspace Correto

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como membro do workspace A e tentar gerar relatório PDF com o ID do workspace B via Swagger e verificar se o sistema rejeita a requisição e retorna erro de acesso negado |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Sistema retorna erro e nenhum PDF é gerado com dados de workspace não autorizado |
| Referência ao Modo de Falha | Modo de Falha 11 — PDF com dados de workspace errado (RPN=54) |

### CT-12 – Teste de Geração Assíncrona de PDF

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Solicitar a geração de um relatório PDF com grande volume de registros e verificar se a interface permanece responsiva durante o processamento exibindo indicador de carregamento. Verificar que o download é iniciado automaticamente em até 10 segundos |
| Tipo de Teste | Teste de desempenho e usabilidade |
| Critério de Aceitação | Interface não trava durante a geração e o PDF é disponibilizado em até 10 segundos |
| Referência ao Modo de Falha | Modo de Falha 12 — PDF bloqueia a interface (RPN=100) |

### CT-13 – Teste de PDF sem Registros no Período

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Solicitar geração de PDF em um período sem registros ou com categorias sem entradas e verificar se o sistema exibe mensagem informando ausência de dados em vez de gerar arquivo vazio |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Sistema exibe mensagem de ausência de dados e nenhum PDF vazio é gerado |
| Referência ao Modo de Falha | Modo de Falha 13 — PDF gerado sem registros (RPN=54) |

### CT-14 – Teste de Geração de Convite por Não-Admin

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como membro comum e tentar gerar código de convite via Swagger e verificar se o sistema retorna HTTP 403 e bloqueia a operação |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Sistema retorna HTTP 403 para qualquer tentativa de geração de convite por membro não administrador |
| Referência ao Modo de Falha | Modo de Falha 14 — Convite gerado por não-admin (RPN=72) |

### CT-15 – Teste de Persistência após Reinicialização Docker

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Registrar dados no sistema e reinicializar os containers Docker. Após a reinicialização verificar se todos os dados registrados anteriormente permanecem disponíveis no sistema |
| Tipo de Teste | Teste de infraestrutura e confiabilidade |
| Critério de Aceitação | Todos os dados registrados antes da reinicialização devem estar disponíveis após o reinício dos containers |
| Referência ao Modo de Falha | Modo de Falha 15 — Perda de dados com reinicialização Docker (RPN=72) |

---

## Responsável: Ana Luiza Rodrigues Machado

### CT-16 – Teste de Desempenho das Operações Principais

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Executar as operações principais do sistema como login, registro de entrada e visualização do histórico e medir o tempo de resposta via aba Network do navegador e via Swagger com até 100 usuários simultâneos |
| Tipo de Teste | Teste de desempenho |
| Critério de Aceitação | Pelo menos 90% das requisições devem ter tempo de resposta igual ou inferior a 150 ms |
| Referência ao Modo de Falha | Modo de Falha 16 — Desempenho acima de 150ms (RPN=96) |

### CT-17 – Teste de Compatibilidade entre Navegadores

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Executar as funcionalidades principais do sistema nos navegadores Google Chrome, Microsoft Edge e Mozilla Firefox e verificar se todas as telas renderizam corretamente e todas as ações funcionam sem erros em cada um dos navegadores |
| Tipo de Teste | Teste de compatibilidade manual cross-browser |
| Critério de Aceitação | Todas as funcionalidades principais operam sem erros nos três navegadores testados |
| Referência ao Modo de Falha | Modo de Falha 17 — Incompatibilidade com Firefox ou Edge (RPN=100) |

### CT-18 – Teste de Responsividade em Dispositivos Móveis

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Acessar o sistema em diferentes resoluções de tela usando emuladores de dispositivos móveis no navegador e verificar se todas as telas e funcionalidades estão visíveis e utilizáveis |
| Tipo de Teste | Teste de usabilidade e responsividade |
| Critério de Aceitação | Todas as telas devem ser utilizáveis em resoluções a partir de 360px de largura sem quebra de layout |
| Referência ao Modo de Falha | Modo de Falha 18 — Interface não responsiva em dispositivos móveis (RPN=84) |

### CT-19 – Teste de Mensagens de Erro ao Usuário

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Provocar erros de validação em diferentes fluxos do sistema e verificar se o front-end exibe mensagens claras e orientativas para o usuário em vez de mensagens genéricas ou sem informação |
| Tipo de Teste | Teste de usabilidade manual |
| Critério de Aceitação | Todas as situações de erro devem exibir mensagem específica que oriente o usuário sobre como proceder |
| Referência ao Modo de Falha | Modo de Falha 19 — Mensagens de erro genéricas (RPN=75) |

### CT-20 – Teste de Tempo de Carregamento Inicial

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Medir o tempo de carregamento inicial da aplicação usando a ferramenta Lighthouse do Chrome e a aba Network e verificar se o tempo está dentro do limite aceitável |
| Tipo de Teste | Teste de performance com Lighthouse |
| Critério de Aceitação | Tempo de carregamento inicial deve ser inferior a 3 segundos em conexão padrão |
| Referência ao Modo de Falha | Modo de Falha 20 — Tempo de carregamento inicial elevado (RPN=60) |

---

## Responsável: Flavio Oliveira Morais Leite

### CT-21 – Teste de Acesso a Workspace Não Autorizado

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como usuário que não é membro de um workspace e tentar acessar os dados desse workspace via Swagger e verificar se o sistema retorna HTTP 403 e bloqueia o acesso |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Nenhum usuário consegue acessar dados de workspace do qual não faz parte |
| Referência ao Modo de Falha | Modo de Falha 21 — Acesso a workspace não autorizado (RPN=81) |

### CT-22 – Teste de Dados Sensíveis em Logs

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Executar operações com dados de saúde no sistema e verificar os logs gerados pelo servidor para confirmar que nenhum dado sensível como conteúdo de entradas do diário, e-mails ou senhas está sendo registrado nos logs |
| Tipo de Teste | Auditoria de logs em ambiente de desenvolvimento |
| Critério de Aceitação | Nenhum dado sensível de saúde ou pessoal deve aparecer nos logs do sistema |
| Referência ao Modo de Falha | Modo de Falha 22 — Dados de saúde expostos em logs (RPN=120) |

### CT-23 – Teste de Transferência de Admin para Usuário Inválido

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar transferir a administração do workspace para um usuário que não é membro do workspace via Swagger e verificar se o sistema bloqueia a operação e retorna erro adequado |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Sistema impede transferência para usuário não membro e retorna mensagem de erro |
| Referência ao Modo de Falha | Modo de Falha 23 — Transferência para usuário inválido (RPN=48) |

### CT-24 – Teste de Monitoramento de Disponibilidade

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Monitorar o uptime do sistema durante um período e verificar se o tempo de indisponibilidade está dentro do limite de 1h45min por ano correspondente a 99,98% de disponibilidade |
| Tipo de Teste | Teste de monitoramento de infraestrutura |
| Critério de Aceitação | Tempo de indisponibilidade não deve ultrapassar aproximadamente 1h45min por ano |
| Referência ao Modo de Falha | Modo de Falha 24 — Indisponibilidade acima do limite (RPN=96) |

### CT-25 – Teste de Vazamento de Memória

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Executar o sistema continuamente por 30 minutos realizando operações variadas e monitorar o uso de memória do processo do servidor para verificar se há crescimento anormal |
| Tipo de Teste | Teste de performance com monitoramento de memória |
| Critério de Aceitação | Uso de memória deve permanecer estável sem crescimento contínuo durante 30 minutos de uso |
| Referência ao Modo de Falha | Modo de Falha 25 — Vazamento de memória (RPN=84) |

---

## Responsável: Jair Ramos Santos

### CT-26 – Teste de Workspace sem Sujeito Acompanhado

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar criar um workspace sem preencher o campo do sujeito acompanhado e verificar se o sistema impede a criação e exibe mensagem de erro indicando o campo obrigatório |
| Tipo de Teste | Teste funcional de validação de formulário |
| Critério de Aceitação | Sistema impede a criação e destaca o campo obrigatório com mensagem de erro |
| Referência ao Modo de Falha | Modo de Falha 26 - Workspace sem sujeito acompanhado (RPN=63) |

### CT-27 – Teste de Exclusão Lógica de Registros

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Excluir um registro pelo sistema e verificar diretamente no banco de dados se o registro recebeu status igual a deleted e o campo deleted_at foi preenchido e que nenhuma linha foi removida fisicamente da tabela |
| Tipo de Teste | Teste de integridade de banco de dados |
| Critério de Aceitação | Registro permanece na tabela com status deleted e timestamp de exclusão preenchido |
| Referência ao Modo de Falha | Modo de Falha 27 - Exclusão física em vez de lógica (RPN=96) |

### CT-28 – Teste de Exclusão Completa de Dados LGPD

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Solicitar a exclusão completa de uma conta de usuário e verificar no banco de dados se todos os dados relacionados foram removidos incluindo conta, vínculos com workspaces, entradas do diário de autoria e registros de auditoria vinculados ao usuário |
| Tipo de Teste | Teste de conformidade LGPD com verificação no banco |
| Critério de Aceitação | Nenhum dado pessoal do usuário deve permanecer no banco após a exclusão |
| Referência ao Modo de Falha | Modo de Falha 28 - LGPD dados incompletos (RPN=90) |

### CT-29 – Teste de Bloqueio de Exclusão para Admin com Membros Ativos

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como administrador de um workspace com membros ativos e iniciar o fluxo de exclusão de conta. Verificar se o sistema bloqueia o processo e exibe aviso solicitando a transferência da administração antes de prosseguir |
| Tipo de Teste | Teste funcional de fluxo de exclusão |
| Critério de Aceitação | Sistema impede a exclusão e exibe o aviso com opção de transferir a administração |
| Referência ao Modo de Falha | Modo de Falha 29 - Admin sem transferência (RPN=96) |

### CT-30 – Teste de Link de Redefinição de Senha

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Gerar um link de redefinição de senha, utilizá-lo uma vez e tentar utilizá-lo novamente para verificar se o sistema rejeita o segundo uso. Em seguida gerar novo link, aguardar 1 hora e verificar se o link expirado é rejeitado |
| Tipo de Teste | Teste de segurança funcional |
| Critério de Aceitação | Link de redefinição deve ser válido por apenas 1 hora e para um único uso |
| Referência ao Modo de Falha | Modo de Falha 30 - Link de senha reutilizado (RPN=72) |

---

## Responsável: Derick Rangel Cordeiro de Oliveira

### CT-31 – Teste de Edição por Não-Autor

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como usuário B e tentar editar um registro criado pelo usuário A enviando requisição de edição via Swagger com o token de B e verificar se o sistema retorna HTTP 403 e mantém o registro original intacto |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Sistema retorna HTTP 403 e nenhuma alteração é realizada no registro |
| Referência ao Modo de Falha | Modo de Falha 31 - Edição por não-autor (RPN=81) |

### CT-32 – Teste de Indicação Visual de Edição

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Editar um registro e verificar se o card no histórico exibe a tag visual indicando que o registro foi editado com a data e hora da alteração visíveis para todos os membros |
| Tipo de Teste | Teste funcional visual |
| Critério de Aceitação | Card do registro editado deve exibir indicação visual de edição com timestamp da alteração |
| Referência ao Modo de Falha | Modo de Falha 32 - Edição sem indicação visual (RPN=42) |

### CT-33 – Teste de Exclusão por Membro sem Permissão

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Autenticar como membro comum e tentar excluir um registro de outro membro via Swagger e verificar se o sistema retorna HTTP 403 e o registro permanece no histórico |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Critério de Aceitação | Sistema retorna HTTP 403 e o registro não é alterado |
| Referência ao Modo de Falha | Modo de Falha 33 - Membro comum exclui registro alheio (RPN=72) |

### CT-34 – Teste de Confirmação antes da Exclusão

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Clicar no botão de exclusão de um registro e verificar se o sistema exibe o modal de confirmação antes de executar a exclusão. Verificar também se ao cancelar no modal o registro permanece intacto |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Sistema sempre exibe modal de confirmação antes de excluir e cancela a operação se o usuário desistir |
| Referência ao Modo de Falha | Modo de Falha 34 - Exclusão sem confirmação (RPN=42) |

### CT-35 – Teste de Timestamp Gerado pelo Servidor

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Enviar requisição de criação de entrada via Swagger com campo created_at manipulado para data futura ou passada e verificar se o sistema ignora o valor enviado e usa o timestamp gerado pelo servidor |
| Tipo de Teste | Teste de integridade de dados via Swagger |
| Critério de Aceitação | O campo created_at salvo deve sempre corresponder ao momento real do salvamento no servidor independente do valor enviado pelo cliente |
| Referência ao Modo de Falha | Modo de Falha 35 - Timestamp manipulado pelo cliente (RPN=96) |

---

## Responsável: Letícia Rodrigues de Souza

### CT-36 – Teste de Bloqueio por Força Bruta

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Realizar 5 tentativas consecutivas de login com senha incorreta e verificar se o login é bloqueado por 30 minutos. Tentar novamente durante o bloqueio e verificar se o timer é resetado para 30 minutos |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Login bloqueado após 5 tentativas incorretas por 30 minutos, com timer resetado a cada nova tentativa durante o bloqueio |
| Referência ao Modo de Falha | Modo de Falha 36 - Sem bloqueio por força bruta (RPN=128) |

### CT-37 – Teste de Destaque Visual de Entradas do Sujeito

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Registrar uma entrada como sujeito acompanhado e verificar se o card exibe borda e indicação visual diferenciada em relação aos cards de outros membros |
| Tipo de Teste | Teste funcional visual |
| Critério de Aceitação | Entradas do sujeito devem ter aparência visivelmente diferente das entradas de outros membros no histórico |
| Referência ao Modo de Falha | Modo de Falha 37 - Entradas do sujeito sem destaque visual (RPN=30) |

### CT-38 – Teste de Workspace Pessoal com Flag `is_subject`

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Criar um workspace pessoal e verificar diretamente no banco de dados se o usuário criador foi registrado como membro com a flag `is_subject` ativa |
| Tipo de Teste | Teste funcional com verificação no banco |
| Critério de Aceitação | Usuário criador de workspace pessoal deve ter flag is_subject igual a true na tabela WorkspaceMember |
| Referência ao Modo de Falha | Modo de Falha 38 - Workspace pessoal sem flag `is_subject` (RPN=63) |

### CT-39 – Teste de Código de Convite Expirado

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Gerar um código de convite e manipular a data de expiração no banco para simular expiração. Tentar usar o código expirado e verificar se o sistema recusa o ingresso com mensagem de erro adequada |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Sistema rejeita código expirado e exibe mensagem informando que o prazo venceu |
| Referência ao Modo de Falha | Modo de Falha 39 - Código de convite expirado aceito (RPN=72) |

### CT-40 – Teste de Entrada com Campos Obrigatórios em Branco

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Tentar registrar uma entrada no diário sem preencher os campos obrigatórios de título e descrição e verificar se o sistema bloqueia o envio tanto no front-end quanto no back-end retornando HTTP 400 |
| Tipo de Teste | Teste funcional de validação front-end e back-end via Swagger |
| Critério de Aceitação | Sistema bloqueia o registro em ambas as camadas e retorna mensagem de erro com os campos pendentes |
| Referência ao Modo de Falha | Modo de Falha 40 - Entrada com campos em branco (RPN=84) |

---

## Responsável: Maria Sabrina Pinho dos Santos

### CT-41 - Teste de Acesso de Membro Removido

| Campo | Descrição |
|-------|----------|
| Descrição do Teste | Remover um membro do workspace e em seguida usar o token JWT desse membro para tentar acessar os dados do workspace via Swagger e verificar se o sistema bloqueia o acesso | 
| Tipo de Teste | Teste de controle de acesso via Swagger | 
| Critério de Aceitação | Membro removido não deve conseguir acessar nenhum dado do workspace após a remoção. | 
| Referência ao Modo de Falha | Modo de Falha 41 - Membro removido acessa workspace (RPN=81) | 

### CT- 42 – Teste de PDF sem Registros Deletados.

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Excluir alguns registros do workspace e em seguida gerar o relatório PDF. Verificar se os registros excluídos não aparecem no PDF gerado. |
| Tipo de Teste | Teste funcional manual |
| Critério de Aceitação | Registros com status deleted não devem aparecer em nenhum relatório PDF gerado |
| Referência ao Modo de Falha | Modo de Falha 42 - PDF com registros deletados (RPN=63) |

### CT-43 – Teste de Carga com 1000 Usuários Simultâneos

| Campo | Descrição |
|-------|-----------|
| Descrição do Teste | Simular 1000 acessos simultâneos ao sistema usando ferramenta de teste de carga e verificar se o tempo de resposta permanece dentro do limite definido no RNF-001 e se o sistema não apresenta erros ou quedas. |
| Tipo de Teste | Teste de carga e escalabilidade. |
| Critério de Aceitação | Sistema mantém tempo de resposta dentro do limite com até 1000 usuários simultâneos sem erros. |
| Referência ao Modo de Falha | Modo de Falha 43 - Escalabilidade insuficiente (RPN=112) | 

### CT-44 – Teste de Feedback de Erro de Validação ao Usuário     

| Campo | Descrição |             
|-------|-----------|        
| Descrição do Teste | Provocar erros de validação no back-end e verificar se o front-end exibe mensagem de erro específica e compreensível para o usuário em vez de exibir mensagem genérica ou nenhuma mensagem. |
| Tipo de Teste | Teste de usabilidade manual |
| Critério de Aceitação | Todo erro de validação da API deve ser traduzido em mensagem clara e orientativa para o usuário no front-end |
| Referência ao Modo de Falha | Modo de Falha 44 - Erro de validação sem feedback (RPN=72) |              

### CT-45 – Teste de Backup Automático do Banco de Dados              

| Campo | Descrição |              
|-------|-----------|
| Descrição do Teste | Verificar se a rotina de backup automático do MariaDB está configurada e funcionando. Simular perda de dados e testar se o sistema consegue ser restaurado a partir do backup mais recente |           
| Tipo de Teste | Teste de infraestrutura e recuperação de desastres |                         
| Critério de Aceitação | Backup automático deve ser gerado periodicamente e permitir restauração completa dos dados. |
| Referência ao Modo de Falha | Modo de Falha 45 - Backup automático não configurado (RPN=135) | 

## 3. Resumo das Ações de Controle

| Código | Responsável | Teste | Modo de Falha Controlado | RPN |
|--------|-------------|-------|----------------------------|-----|
| CT-01 | Pedro | Validação do Token JWT | 1 — Token JWT não validado | 81 | 
| CT-02 | Pedro | Cadastro com e-mail duplicado | 2 — Cadastro com e-mail duplicado | 84 |
| CT-03 | Pedro | Senha fraca no cadastro | 3 — Senha fraca aceita | 140 | 
| CT-04 | Pedro | Token após logout | 4 — Sessão não encerrada após logout. | 128 |
| CT-05 | Pedro | Alteração de dados sem confirmação | 5 — Dados de perfil sem confirmação. | 84 |
| CT-06 | Gabriel | Autoria do registro | 6 — author_id incorreto | 72 |
| CT-07 | Gabriel | Categoria inválida na entrada | 7 — Categoria de entrada inválida | 54 |
| CT-08 | Gabriel | Registros deletados no histórico | 8 — Histórico exibe registros deletados. | 42 |
| CT-09 | Gabriel | Filtro por categoria | 9 — Filtro por categoria incorreto | 36 |
| CT-10 | Gabriel | Registro no AuditLog | 10 — AuditLog incompleto | 128 |
| CT-11 | Anna | PDF com dados corretos | 11 — PDF com dados errados | 54 |
| CT-12 | Anna | Geração assíncrona de PDF | 12 — PDF bloqueia interface | 100 |
| CT-13 | Anna | PDF sem registros no período | 13 — PDF gerado sem registros | 54 |
| CT-14 | Anna | Convite por não-admin | 14 — Convite gerado por não-admin | 72 |
| CT-15 | Anna | Persistência após Docker | 15 — Perda de dados Docker | 72 |
| CT-16 | Ana | Desempenho das operações | 16 — Desempenho acima de 150ms | 96 |
| CT-17 | Ana | Compatibilidade de navegadores | 17 — Incompatibilidade Firefox e Edge | 100 |
| CT-18 | Ana | Responsividade em móveis | 18 — Interface não responsiva | 84 |
| CT-19 | Ana | Mensagens de erro ao usuário | 19 — Mensagens de erro genéricas | 75 |
| CT-20 | Ana | Tempo de carregamento inicial | 20 — Carregamento inicial elevado | 60 |
| CT-21 | Flavio | Acesso a workspace não autorizado | 21 — Acesso indevido ao workspace | 81 |
| CT-22 | Flavio | Dados sensíveis em logs | 22 — Dados expostos em logs | 120 |
| CT-23 | Flavio | Transferência para usuário inválido | 23 — Transferência para usuário inválido | 48 |
| CT-24 | Flavio | Monitoramento de disponibilidade | 24 — Indisponibilidade acima do limite | 96 |
| CT-25 | Flavio | Vazamento de memória | 25 — Vazamento de memória | 84 |
| CT-26 | Jair | Workspace sem sujeito | 26 — Workspace sem sujeito | 63 |
| CT-27 | Jair | Exclusão lógica de registros | 27 — Exclusão física em vez de lógica | 96 |
| CT-28 | Jair | Exclusão completa LGPD | 28 — LGPD dados incompletos | 90 |
| CT-29 | Jair | Bloqueio para admin com membros | 29 — Admin sem transferência | 96 |
| CT-30 | Jair | Link de redefinição de senha | 30 — Link senha reutilizado | 72 |
| CT-31 | Derick | Edição por não-autor | 31 — Edição por não-autor | 81 |
| CT-32 | Derick | Indicação visual de edição | 32 — Edição sem indicação visual | 42 |
| CT-33 | Derick | Exclusão por membro sem permissão | 33 — Membro exclui registro alheio | 72 |
| CT-34 | Derick | Confirmação antes da exclusão | 34 — Exclusão sem confirmação | 42 |
| CT-35 | Derick | Timestamp gerado pelo servidor | 35 — Timestamp manipulado pelo cliente | 96 |
| CT-36 | Letícia | Bloqueio por força bruta | 36 — Sem bloqueio por força bruta | 128 |
| CT-37 | Letícia | Destaque visual de entradas do sujeito | 37 — Entradas do sujeito sem destaque | 30 |
| CT-38 | Letícia | Workspace pessoal com is_subject | 38 — Workspace pessoal sem is_subject | 63 |
| CT-39 | Letícia | Código de convite expirado | 39 — Convite expirado aceito | 72 |
| CT-40 | Letícia | Entrada com campos em branco | 40 — Entrada com campos em branco | 84 |
| CT-41 | Maria Sabrina | Acesso de membro removido | 41 — Membro removido acessa workspace | 81 |
| CT-42 | Maria Sabrina | PDF sem registros deletados | 42 — PDF com registros deletados | 63 |
| CT-43 | Maria Sabrina | Carga com 1000 usuários | 43 — Escalabilidade insuficiente | 112 |
| CT-44 | Maria Sabrina | Feedback de erro de validação | 44 — Erro de validação sem feedback | 72 |
| CT-45 | Maria Sabrina | Backup automático do banco | 45 — Backup automático não configurado | 135 |

---

## 4. Referências

- CARPINETTI, Luiz Cesar Ribeiro. Gestão da qualidade. São Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Lígia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software — Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.