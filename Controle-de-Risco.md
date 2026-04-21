# Controle de Risco

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026

---

## 1. Introducao

Esta pagina descreve as acoes de controle baseadas em testes definidas a partir da analise FMEA do sistema Elo de Cuidado. Cada acao esta vinculada ao modo de falha que controla e inclui uma descricao do teste a ser executado para verificar se a falha foi prevenida ou detectada.

---

## 2. Acoes de Controle por Teste

---

## Responsavel: Pedro Antonio Aires Coelho

### CT-01 – Teste de Validacao do Token JWT

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Tentar acessar rotas protegidas do sistema sem token de autenticacao ou com token expirado e verificar se o sistema retorna erro HTTP 401 e bloqueia o acesso |
| Tipo de Teste | Teste de seguranca manual via Swagger e navegador |
| Criterio de Aceitacao | 100% das rotas protegidas devem retornar HTTP 401 quando acessadas sem token valido |
| Referencia ao Modo de Falha | Modo de Falha 1 — Token JWT nao validado (RPN=81) |

### CT-02 – Teste de Cadastro com E-mail Duplicado

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Tentar cadastrar um novo usuario com um e-mail ja existente no banco e verificar se o sistema bloqueia o cadastro e exibe mensagem de erro informando que o e-mail ja esta em uso |
| Tipo de Teste | Teste funcional manual |
| Criterio de Aceitacao | Sistema impede cadastro duplicado e exibe mensagem de erro clara ao usuario |
| Referencia ao Modo de Falha | Modo de Falha 2 — Cadastro com e-mail duplicado (RPN=84) |

### CT-03 – Teste de Senha Fraca no Cadastro

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Tentar cadastrar usuario com senhas simples como 123456 e abc e verificar se o sistema bloqueia o cadastro e exige criterios minimos de complexidade |
| Tipo de Teste | Teste funcional via Swagger e front-end |
| Criterio de Aceitacao | Sistema rejeita senhas que nao atendam aos criterios minimos definidos |
| Referencia ao Modo de Falha | Modo de Falha 3 — Senha fraca aceita (RPN=140) |

### CT-04 – Teste de Token Apos Logout

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Realizar logout no sistema e em seguida usar o token JWT capturado antes do logout para tentar acessar rotas protegidas via Swagger e verificar se o acesso e bloqueado |
| Tipo de Teste | Teste de seguranca via Swagger |
| Criterio de Aceitacao | Token deve ser invalido imediatamente apos o logout e retornar HTTP 401 |
| Referencia ao Modo de Falha | Modo de Falha 4 — Sessao nao encerrada apos logout (RPN=128) |

### CT-05 – Teste de Alteracao de Dados sem Confirmacao de Senha

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Tentar alterar e-mail ou senha do usuario sem informar a senha atual e verificar se o sistema bloqueia a operacao e solicita confirmacao da senha |
| Tipo de Teste | Teste funcional manual |
| Criterio de Aceitacao | Sistema exige confirmacao da senha atual antes de salvar qualquer alteracao de dados sensiveis |
| Referencia ao Modo de Falha | Modo de Falha 5 — Dados de perfil sem confirmacao de senha (RPN=84) |

---

## Responsavel: Gabriel Eduardo Barbosa da Silva

### CT-06 – Teste de Autoria do Registro

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Registrar uma entrada autenticado como usuario A e verificar no banco de dados se o author_id salvo corresponde ao ID do usuario A. Tentar enviar requisicao forjada com author_id de outro usuario e verificar se o sistema ignora o valor enviado |
| Tipo de Teste | Teste de integridade de dados via Swagger |
| Criterio de Aceitacao | O author_id salvo deve sempre corresponder ao usuario autenticado pelo token JWT independente do que foi enviado no corpo da requisicao |
| Referencia ao Modo de Falha | Modo de Falha 6 — author_id incorreto (RPN=72) |

### CT-07 – Teste de Categoria Invalida na Entrada

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Enviar requisicao de criacao de entrada via Swagger com valor de categoria fora do enum predefinido e verificar se o sistema retorna HTTP 400 e rejeita o registro |
| Tipo de Teste | Teste funcional via Swagger |
| Criterio de Aceitacao | Sistema rejeita categorias invalidas e retorna mensagem de erro indicando os valores aceitos |
| Referencia ao Modo de Falha | Modo de Falha 7 — Categoria de entrada invalida (RPN=54) |

### CT-08 – Teste de Exibicao de Registros Deletados no Historico

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Excluir um registro e verificar se ele desaparece do historico exibido aos membros. Verificar diretamente no banco que o registro permanece com status deleted mas nao aparece na listagem |
| Tipo de Teste | Teste funcional com verificacao no banco |
| Criterio de Aceitacao | Registros com status deleted nao devem aparecer no historico para nenhum membro |
| Referencia ao Modo de Falha | Modo de Falha 8 — Historico exibe registros deletados (RPN=42) |

### CT-09 – Teste de Filtro por Categoria

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Aplicar filtro por cada categoria disponivel no historico e verificar se apenas registros da categoria selecionada sao exibidos e o contador e atualizado corretamente |
| Tipo de Teste | Teste funcional manual |
| Criterio de Aceitacao | Filtro por categoria exibe apenas registros correspondentes sem misturar outras categorias |
| Referencia ao Modo de Falha | Modo de Falha 9 — Filtro por categoria incorreto (RPN=36) |

### CT-10 – Teste de Registro no AuditLog

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Executar acoes sensiveis no sistema como editar um registro excluir um registro e remover um membro. Apos cada acao verificar diretamente na tabela AuditLog se o registro foi criado com as informacoes corretas de usuario acao entidade afetada e timestamp |
| Tipo de Teste | Teste de auditoria com verificacao direta no banco |
| Criterio de Aceitacao | 100% das acoes sensiveis devem gerar um registro correspondente na tabela AuditLog |
| Referencia ao Modo de Falha | Modo de Falha 10 — AuditLog incompleto (RPN=128) |

---

## Responsavel: Anna Julia Curcio Marques

### CT-11 – Teste de PDF com Dados do Workspace Correto

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Autenticar como membro do workspace A e tentar gerar relatorio PDF com o ID do workspace B via Swagger e verificar se o sistema rejeita a requisicao e retorna erro de acesso negado |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Criterio de Aceitacao | Sistema retorna erro e nenhum PDF e gerado com dados de workspace nao autorizado |
| Referencia ao Modo de Falha | Modo de Falha 11 — PDF com dados de workspace errado (RPN=54) |

### CT-12 – Teste de Geracao Assincrona de PDF

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Solicitar a geracao de um relatorio PDF com grande volume de registros e verificar se a interface permanece responsiva durante o processamento exibindo indicador de carregamento. Verificar que o download e iniciado automaticamente em ate 10 segundos |
| Tipo de Teste | Teste de desempenho e usabilidade |
| Criterio de Aceitacao | Interface nao trava durante a geracao e o PDF e disponibilizado em ate 10 segundos |
| Referencia ao Modo de Falha | Modo de Falha 12 — PDF bloqueia a interface (RPN=100) |

### CT-13 – Teste de PDF sem Registros no Periodo

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Solicitar geracao de PDF em um periodo sem registros ou com categorias sem entradas e verificar se o sistema exibe mensagem informando ausencia de dados em vez de gerar arquivo vazio |
| Tipo de Teste | Teste funcional manual |
| Criterio de Aceitacao | Sistema exibe mensagem de ausencia de dados e nenhum PDF vazio e gerado |
| Referencia ao Modo de Falha | Modo de Falha 13 — PDF gerado sem registros (RPN=54) |

### CT-14 – Teste de Geracao de Convite por Nao-Admin

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Autenticar como membro comum e tentar gerar codigo de convite via Swagger e verificar se o sistema retorna HTTP 403 e bloqueia a operacao |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Criterio de Aceitacao | Sistema retorna HTTP 403 para qualquer tentativa de geracao de convite por membro nao administrador |
| Referencia ao Modo de Falha | Modo de Falha 14 — Convite gerado por nao-admin (RPN=72) |

### CT-15 – Teste de Persistencia apos Reinicializacao Docker

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Registrar dados no sistema e reinicializar os containers Docker. Apos a reinicializacao verificar se todos os dados registrados anteriormente permanecem disponiveis no sistema |
| Tipo de Teste | Teste de infraestrutura e confiabilidade |
| Criterio de Aceitacao | Todos os dados registrados antes da reinicializacao devem estar disponiveis apos o reinicio dos containers |
| Referencia ao Modo de Falha | Modo de Falha 15 — Perda de dados com reinicializacao Docker (RPN=72) |

---

## Responsavel: Ana Luiza Rodrigues Machado

### CT-16 – Teste de Desempenho das Operacoes Principais

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Executar as operacoes principais do sistema como login registro de entrada e visualizacao do historico e medir o tempo de resposta via aba Network do navegador e via Swagger com ate 100 usuarios simultaneos |
| Tipo de Teste | Teste de desempenho |
| Criterio de Aceitacao | Pelo menos 90% das requisicoes devem ter tempo de resposta igual ou inferior a 150 ms |
| Referencia ao Modo de Falha | Modo de Falha 16 — Desempenho acima de 150ms (RPN=96) |

### CT-17 – Teste de Compatibilidade entre Navegadores

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Executar as funcionalidades principais do sistema nos navegadores Google Chrome Microsoft Edge e Mozilla Firefox e verificar se todas as telas renderizam corretamente e todas as acoes funcionam sem erros em cada um dos navegadores |
| Tipo de Teste | Teste de compatibilidade manual cross-browser |
| Criterio de Aceitacao | Todas as funcionalidades principais operam sem erros nos tres navegadores testados |
| Referencia ao Modo de Falha | Modo de Falha 17 — Incompatibilidade com Firefox ou Edge (RPN=100) |

### CT-18 – Teste de Responsividade em Dispositivos Moveis

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Acessar o sistema em diferentes resolucoes de tela usando emuladores de dispositivos moveis no navegador e verificar se todas as telas e funcionalidades estao visiveis e utilizaveis |
| Tipo de Teste | Teste de usabilidade e responsividade |
| Criterio de Aceitacao | Todas as telas devem ser utilizaveis em resolucoes a partir de 360px de largura sem quebra de layout |
| Referencia ao Modo de Falha | Modo de Falha 18 — Interface nao responsiva em dispositivos moveis (RPN=84) |

### CT-19 – Teste de Mensagens de Erro ao Usuario

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Provocar erros de validacao em diferentes fluxos do sistema e verificar se o front-end exibe mensagens claras e orientativas para o usuario em vez de mensagens genericas ou sem informacao |
| Tipo de Teste | Teste de usabilidade manual |
| Criterio de Aceitacao | Todas as situacoes de erro devem exibir mensagem especifica que oriente o usuario sobre como proceder |
| Referencia ao Modo de Falha | Modo de Falha 19 — Mensagens de erro genericas (RPN=75) |

### CT-20 – Teste de Tempo de Carregamento Inicial

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Medir o tempo de carregamento inicial da aplicacao usando a ferramenta Lighthouse do Chrome e a aba Network e verificar se o tempo esta dentro do limite aceitavel |
| Tipo de Teste | Teste de performance com Lighthouse |
| Criterio de Aceitacao | Tempo de carregamento inicial deve ser inferior a 3 segundos em conexao padrao |
| Referencia ao Modo de Falha | Modo de Falha 20 — Tempo de carregamento inicial elevado (RPN=60) |

---

## Responsavel: Flavio Oliveira Morais Leite

### CT-21 – Teste de Acesso a Workspace Nao Autorizado

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Autenticar como usuario que nao e membro de um workspace e tentar acessar os dados desse workspace via Swagger e verificar se o sistema retorna HTTP 403 e bloqueia o acesso |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Criterio de Aceitacao | Nenhum usuario consegue acessar dados de workspace do qual nao faz parte |
| Referencia ao Modo de Falha | Modo de Falha 21 — Acesso a workspace nao autorizado (RPN=81) |

### CT-22 – Teste de Dados Sensiveis em Logs

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Executar operacoes com dados de saude no sistema e verificar os logs gerados pelo servidor para confirmar que nenhum dado sensivel como conteudo de entradas do diario e-mails ou senhas esta sendo registrado nos logs |
| Tipo de Teste | Auditoria de logs em ambiente de desenvolvimento |
| Criterio de Aceitacao | Nenhum dado sensivel de saude ou pessoal deve aparecer nos logs do sistema |
| Referencia ao Modo de Falha | Modo de Falha 22 — Dados de saude expostos em logs (RPN=120) |

### CT-23 – Teste de Transferencia de Admin para Usuario Invalido

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Tentar transferir a administracao do workspace para um usuario que nao e membro do workspace via Swagger e verificar se o sistema bloqueia a operacao e retorna erro adequado |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Criterio de Aceitacao | Sistema impede transferencia para usuario nao membro e retorna mensagem de erro |
| Referencia ao Modo de Falha | Modo de Falha 23 — Transferencia para usuario invalido (RPN=48) |

### CT-24 – Teste de Monitoramento de Disponibilidade

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Monitorar o uptime do sistema durante um periodo e verificar se o tempo de indisponibilidade esta dentro do limite de 1h45min por ano correspondente a 99.98% de disponibilidade |
| Tipo de Teste | Teste de monitoramento de infraestrutura |
| Criterio de Aceitacao | Tempo de indisponibilidade nao deve ultrapassar aproximadamente 1h45min por ano |
| Referencia ao Modo de Falha | Modo de Falha 24 — Indisponibilidade acima do limite (RPN=96) |

### CT-25 – Teste de Vazamento de Memoria

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Executar o sistema continuamente por 30 minutos realizando operacoes variadas e monitorar o uso de memoria do processo do servidor para verificar se ha crescimento anormal |
| Tipo de Teste | Teste de performance com monitoramento de memoria |
| Criterio de Aceitacao | Uso de memoria deve permanecer estavel sem crescimento continuo durante 30 minutos de uso |
| Referencia ao Modo de Falha | Modo de Falha 25 — Vazamento de memoria (RPN=84) |

---

## Responsavel: Jair Ramos Santos

### CT-26 – Teste de Workspace sem Sujeito Acompanhado

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Tentar criar um workspace sem preencher o campo do sujeito acompanhado e verificar se o sistema impede a criacao e exibe mensagem de erro indicando o campo obrigatorio |
| Tipo de Teste | Teste funcional de validacao de formulario |
| Criterio de Aceitacao | Sistema impede a criacao e destaca o campo obrigatorio com mensagem de erro |
| Referencia ao Modo de Falha | Modo de Falha 26 — Workspace sem sujeito acompanhado (RPN=63) |

### CT-27 – Teste de Exclusao Logica de Registros

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Excluir um registro pelo sistema e verificar diretamente no banco de dados se o registro recebeu status igual a deleted e o campo deleted_at foi preenchido e que nenhuma linha foi removida fisicamente da tabela |
| Tipo de Teste | Teste de integridade de banco de dados |
| Criterio de Aceitacao | Registro permanece na tabela com status deleted e timestamp de exclusao preenchido |
| Referencia ao Modo de Falha | Modo de Falha 27 — Exclusao fisica em vez de logica (RPN=96) |

### CT-28 – Teste de Exclusao Completa de Dados LGPD

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Solicitar a exclusao completa de uma conta de usuario e verificar no banco de dados se todos os dados relacionados foram removidos incluindo conta vinculos com workspaces entradas do diario de autoria e registros de auditoria vinculados ao usuario |
| Tipo de Teste | Teste de conformidade LGPD com verificacao no banco |
| Criterio de Aceitacao | Nenhum dado pessoal do usuario deve permanecer no banco apos a exclusao |
| Referencia ao Modo de Falha | Modo de Falha 28 — LGPD dados incompletos (RPN=90) |

### CT-29 – Teste de Bloqueio de Exclusao para Admin com Membros Ativos

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Autenticar como administrador de um workspace com membros ativos e iniciar o fluxo de exclusao de conta. Verificar se o sistema bloqueia o processo e exibe aviso solicitando a transferencia da administracao antes de prosseguir |
| Tipo de Teste | Teste funcional de fluxo de exclusao |
| Criterio de Aceitacao | Sistema impede a exclusao e exibe o aviso com opcao de transferir a administracao |
| Referencia ao Modo de Falha | Modo de Falha 29 — Admin sem transferencia (RPN=96) |

### CT-30 – Teste de Link de Redefinicao de Senha

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Gerar um link de redefinicao de senha utiliza-lo uma vez e tentar utiliza-lo novamente para verificar se o sistema rejeita o segundo uso. Em seguida gerar novo link aguardar 1 hora e verificar se o link expirado e rejeitado |
| Tipo de Teste | Teste de seguranca funcional |
| Criterio de Aceitacao | Link de redefinicao deve ser valido por apenas 1 hora e para um unico uso |
| Referencia ao Modo de Falha | Modo de Falha 30 — Link de senha reutilizado (RPN=72) |

---

## Responsavel: Derick Rangel Cordeiro de Oliveira

### CT-31 – Teste de Edicao por Nao-Autor

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Autenticar como usuario B e tentar editar um registro criado pelo usuario A enviando requisicao de edicao via Swagger com o token de B e verificar se o sistema retorna HTTP 403 e mantem o registro original intacto |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Criterio de Aceitacao | Sistema retorna HTTP 403 e nenhuma alteracao e realizada no registro |
| Referencia ao Modo de Falha | Modo de Falha 31 — Edicao por nao-autor (RPN=81) |

### CT-32 – Teste de Indicacao Visual de Edicao

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Editar um registro e verificar se o card no historico exibe a tag visual indicando que o registro foi editado com a data e hora da alteracao visiveis para todos os membros |
| Tipo de Teste | Teste funcional visual |
| Criterio de Aceitacao | Card do registro editado deve exibir indicacao visual de edicao com timestamp da alteracao |
| Referencia ao Modo de Falha | Modo de Falha 32 — Edicao sem indicacao visual (RPN=42) |

### CT-33 – Teste de Exclusao por Membro sem Permissao

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Autenticar como membro comum e tentar excluir um registro de outro membro via Swagger e verificar se o sistema retorna HTTP 403 e o registro permanece no historico |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Criterio de Aceitacao | Sistema retorna HTTP 403 e o registro nao e alterado |
| Referencia ao Modo de Falha | Modo de Falha 33 — Membro comum exclui registro alheio (RPN=72) |

### CT-34 – Teste de Confirmacao antes da Exclusao

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Clicar no botao de exclusao de um registro e verificar se o sistema exibe o modal de confirmacao antes de executar a exclusao. Verificar tambem se ao cancelar no modal o registro permanece intacto |
| Tipo de Teste | Teste funcional manual |
| Criterio de Aceitacao | Sistema sempre exibe modal de confirmacao antes de excluir e cancela a operacao se o usuario desistir |
| Referencia ao Modo de Falha | Modo de Falha 34 — Exclusao sem confirmacao (RPN=42) |

### CT-35 – Teste de Timestamp Gerado pelo Servidor

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Enviar requisicao de criacao de entrada via Swagger com campo created_at manipulado para data futura ou passada e verificar se o sistema ignora o valor enviado e usa o timestamp gerado pelo servidor |
| Tipo de Teste | Teste de integridade de dados via Swagger |
| Criterio de Aceitacao | O campo created_at salvo deve sempre corresponder ao momento real do salvamento no servidor independente do valor enviado pelo cliente |
| Referencia ao Modo de Falha | Modo de Falha 35 — Timestamp manipulado pelo cliente (RPN=96) |

---

## Responsavel: Leticia Rodrigues de Souza

### CT-36 – Teste de Bloqueio por Forca Bruta

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Realizar 5 tentativas consecutivas de login com senha incorreta e verificar se a conta e bloqueada por 15 minutos. Apos o bloqueio tentar novamente e verificar se o sistema impede o acesso |
| Tipo de Teste | Teste funcional manual |
| Criterio de Aceitacao | Conta bloqueada apos 5 tentativas incorretas e desbloqueada automaticamente apos 15 minutos |
| Referencia ao Modo de Falha | Modo de Falha 36 — Sem bloqueio por forca bruta (RPN=128) |

### CT-37 – Teste de Destaque Visual de Entradas do Sujeito

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Registrar uma entrada como sujeito acompanhado e verificar se o card exibe borda e indicacao visual diferenciada em relacao aos cards de outros membros |
| Tipo de Teste | Teste funcional visual |
| Criterio de Aceitacao | Entradas do sujeito devem ter aparencia visivelmente diferente das entradas de outros membros no historico |
| Referencia ao Modo de Falha | Modo de Falha 37 — Entradas do sujeito sem destaque visual (RPN=30) |

### CT-38 – Teste de Workspace Pessoal com Flag is_subject

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Criar um workspace pessoal e verificar diretamente no banco de dados se o usuario criador foi registrado como membro com a flag is_subject ativa |
| Tipo de Teste | Teste funcional com verificacao no banco |
| Criterio de Aceitacao | Usuario criador de workspace pessoal deve ter flag is_subject igual a true na tabela WorkspaceMember |
| Referencia ao Modo de Falha | Modo de Falha 38 — Workspace pessoal sem flag is_subject (RPN=63) |

### CT-39 – Teste de Codigo de Convite Expirado

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Gerar um codigo de convite e manipular a data de expiracao no banco para simular expiração. Tentar usar o codigo expirado e verificar se o sistema recusa o ingresso com mensagem de erro adequada |
| Tipo de Teste | Teste funcional manual |
| Criterio de Aceitacao | Sistema rejeita codigo expirado e exibe mensagem informando que o prazo venceu |
| Referencia ao Modo de Falha | Modo de Falha 39 — Codigo de convite expirado aceito (RPN=72) |

### CT-40 – Teste de Entrada com Campos Obrigatorios em Branco

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Tentar registrar uma entrada no diario sem preencher os campos obrigatorios de titulo e descricao e verificar se o sistema bloqueia o envio tanto no front-end quanto no back-end retornando HTTP 400 |
| Tipo de Teste | Teste funcional de validacao front-end e back-end via Swagger |
| Criterio de Aceitacao | Sistema bloqueia o registro em ambas as camadas e retorna mensagem de erro com os campos pendentes |
| Referencia ao Modo de Falha | Modo de Falha 40 — Entrada com campos em branco (RPN=84) |

---

## Responsavel: Maria Sabrina Pinho dos Santos

### CT-41 – Teste de Acesso de Membro Removido

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Remover um membro do workspace e em seguida usar o token JWT desse membro para tentar acessar os dados do workspace via Swagger e verificar se o sistema bloqueia o acesso |
| Tipo de Teste | Teste de controle de acesso via Swagger |
| Criterio de Aceitacao | Membro removido nao deve conseguir acessar nenhum dado do workspace apos a remocao |
| Referencia ao Modo de Falha | Modo de Falha 41 — Membro removido acessa workspace (RPN=81) |

### CT-42 – Teste de PDF sem Registros Deletados

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Excluir alguns registros do workspace e em seguida gerar o relatorio PDF. Verificar se os registros excluidos nao aparecem no PDF gerado |
| Tipo de Teste | Teste funcional manual |
| Criterio de Aceitacao | Registros com status deleted nao devem aparecer em nenhum relatorio PDF gerado |
| Referencia ao Modo de Falha | Modo de Falha 42 — PDF com registros deletados (RPN=63) |

### CT-43 – Teste de Carga com 1000 Usuarios Simultaneos

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Simular 1000 acessos simultaneos ao sistema usando ferramenta de teste de carga e verificar se o tempo de resposta permanece dentro do limite definido no RNF-001 e se o sistema nao apresenta erros ou quedas |
| Tipo de Teste | Teste de carga e escalabilidade |
| Criterio de Aceitacao | Sistema mantem tempo de resposta dentro do limite com ate 1000 usuarios simultaneos sem erros |
| Referencia ao Modo de Falha | Modo de Falha 43 — Escalabilidade insuficiente (RPN=112) |

### CT-44 – Teste de Feedback de Erro de Validacao ao Usuario

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Provocar erros de validacao no back-end e verificar se o front-end exibe mensagem de erro especifica e compreensivel para o usuario em vez de exibir mensagem generica ou nenhuma mensagem |
| Tipo de Teste | Teste de usabilidade manual |
| Criterio de Aceitacao | Todo erro de validacao da API deve ser traduzido em mensagem clara e orientativa para o usuario no front-end |
| Referencia ao Modo de Falha | Modo de Falha 44 — Erro de validacao sem feedback (RPN=72) |

### CT-45 – Teste de Backup Automatico do Banco de Dados

| Campo | Descricao |
|-------|-----------|
| Descricao do Teste | Verificar se a rotina de backup automatico do MariaDB esta configurada e funcionando. Simular perda de dados e testar se o sistema consegue ser restaurado a partir do backup mais recente |
| Tipo de Teste | Teste de infraestrutura e recuperacao de desastres |
| Criterio de Aceitacao | Backup automatico deve ser gerado periodicamente e permitir restauracao completa dos dados |
| Referencia ao Modo de Falha | Modo de Falha 45 — Backup automatico nao configurado (RPN=135) |

---

## 3. Resumo das Acoes de Controle

| Codigo | Responsavel | Teste | Modo de Falha Controlado | RPN |
|--------|-------------|-------|--------------------------|-----|
| CT-01 | Pedro | Validacao do Token JWT | 1 — Token JWT nao validado | 81 |
| CT-02 | Pedro | Cadastro com e-mail duplicado | 2 — Cadastro com e-mail duplicado | 84 |
| CT-03 | Pedro | Senha fraca no cadastro | 3 — Senha fraca aceita | 140 |
| CT-04 | Pedro | Token apos logout | 4 — Sessao nao encerrada apos logout | 128 |
| CT-05 | Pedro | Alteracao de dados sem confirmacao | 5 — Dados de perfil sem confirmacao | 84 |
| CT-06 | Gabriel | Autoria do registro | 6 — author_id incorreto | 72 |
| CT-07 | Gabriel | Categoria invalida na entrada | 7 — Categoria de entrada invalida | 54 |
| CT-08 | Gabriel | Registros deletados no historico | 8 — Historico exibe registros deletados | 42 |
| CT-09 | Gabriel | Filtro por categoria | 9 — Filtro por categoria incorreto | 36 |
| CT-10 | Gabriel | Registro no AuditLog | 10 — AuditLog incompleto | 128 |
| CT-11 | Anna | PDF com dados corretos | 11 — PDF com dados errados | 54 |
| CT-12 | Anna | Geracao assincrona de PDF | 12 — PDF bloqueia interface | 100 |
| CT-13 | Anna | PDF sem registros no periodo | 13 — PDF gerado sem registros | 54 |
| CT-14 | Anna | Convite por nao-admin | 14 — Convite gerado por nao-admin | 72 |
| CT-15 | Anna | Persistencia apos Docker | 15 — Perda de dados Docker | 72 |
| CT-16 | Ana | Desempenho das operacoes | 16 — Desempenho acima de 150ms | 96 |
| CT-17 | Ana | Compatibilidade de navegadores | 17 — Incompatibilidade Firefox e Edge | 100 |
| CT-18 | Ana | Responsividade em moveis | 18 — Interface nao responsiva | 84 |
| CT-19 | Ana | Mensagens de erro ao usuario | 19 — Mensagens de erro genericas | 75 |
| CT-20 | Ana | Tempo de carregamento inicial | 20 — Carregamento inicial elevado | 60 |
| CT-21 | Flavio | Acesso a workspace nao autorizado | 21 — Acesso indevido ao workspace | 81 |
| CT-22 | Flavio | Dados sensiveis em logs | 22 — Dados expostos em logs | 120 |
| CT-23 | Flavio | Transferencia para usuario invalido | 23 — Transferencia para usuario invalido | 48 |
| CT-24 | Flavio | Monitoramento de disponibilidade | 24 — Indisponibilidade acima do limite | 96 |
| CT-25 | Flavio | Vazamento de memoria | 25 — Vazamento de memoria | 84 |
| CT-26 | Jair | Workspace sem sujeito | 26 — Workspace sem sujeito | 63 |
| CT-27 | Jair | Exclusao logica de registros | 27 — Exclusao fisica em vez de logica | 96 |
| CT-28 | Jair | Exclusao completa LGPD | 28 — LGPD dados incompletos | 90 |
| CT-29 | Jair | Bloqueio para admin com membros | 29 — Admin sem transferencia | 96 |
| CT-30 | Jair | Link de redefinicao de senha | 30 — Link senha reutilizado | 72 |
| CT-31 | Derick | Edicao por nao-autor | 31 — Edicao por nao-autor | 81 |
| CT-32 | Derick | Indicacao visual de edicao | 32 — Edicao sem indicacao visual | 42 |
| CT-33 | Derick | Exclusao por membro sem permissao | 33 — Membro exclui registro alheio | 72 |
| CT-34 | Derick | Confirmacao antes da exclusao | 34 — Exclusao sem confirmacao | 42 |
| CT-35 | Derick | Timestamp gerado pelo servidor | 35 — Timestamp manipulado pelo cliente | 96 |
| CT-36 | Leticia | Bloqueio por forca bruta | 36 — Sem bloqueio por forca bruta | 128 |
| CT-37 | Leticia | Destaque visual de entradas do sujeito | 37 — Entradas do sujeito sem destaque | 30 |
| CT-38 | Leticia | Workspace pessoal com is_subject | 38 — Workspace pessoal sem is_subject | 63 |
| CT-39 | Leticia | Codigo de convite expirado | 39 — Convite expirado aceito | 72 |
| CT-40 | Leticia | Entrada com campos em branco | 40 — Entrada com campos em branco | 84 |
| CT-41 | Maria Sabrina | Acesso de membro removido | 41 — Membro removido acessa workspace | 81 |
| CT-42 | Maria Sabrina | PDF sem registros deletados | 42 — PDF com registros deletados | 63 |
| CT-43 | Maria Sabrina | Carga com 1000 usuarios | 43 — Escalabilidade insuficiente | 112 |
| CT-44 | Maria Sabrina | Feedback de erro de validacao | 44 — Erro de validacao sem feedback | 72 |
| CT-45 | Maria Sabrina | Backup automatico do banco | 45 — Backup automatico nao configurado | 135 |

---

## 4. Referencias

- CARPINETTI, Luiz Cesar Ribeiro. Gestao da qualidade. Sao Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software — Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.
