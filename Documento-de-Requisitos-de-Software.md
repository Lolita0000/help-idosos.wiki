# Documento de Requisitos de Software

**Projeto:** Elo de Cuidado

---

## 1. Introdução

### 1.1 Propósito do documento

O documento tem como objetivo apresentar e organizar os requisitos do sistema Elo de Cuidado, servindo como base para o desenvolvimento, testes e evolução da aplicação. A ideia é garantir que todas as funcionalidades e regras de negócio estejam bem definidas, facilitando o entendimento entre todos os envolvidos no projeto.

### 1.2 Definições, acrônimos e abreviações

| Termo | Definição |
|-------|-----------|
| Workspace | Espaço onde acontece o acompanhamento de uma pessoa, reunindo os membros envolvidos no cuidado. |
| Sujeito | Pessoa que está sendo acompanhada no workspace. |
| Membro | Usuário que participa de um workspace. |
| Administrador | Membro responsável por gerenciar o workspace, como adicionar pessoas e gerar convites. |
| Entry (Registro) | Anotação feita no diário de saúde. |
| CRUD | Conjunto de operações básicas do sistema: criar, visualizar, editar e excluir. |
| LGPD | Lei Geral de Proteção de Dados, responsável por regulamentar o uso de dados pessoais. |
| AuditLog | Registro das ações importantes realizadas dentro do sistema. |
| JWT | Padrão de autenticação utilizado para controle de acesso entre cliente e servidor. |
| SPA | Single Page Application — modelo de aplicação web em que a página é carregada uma vez e atualizada dinamicamente. |
| ORM | Técnica de mapeamento objeto-relacional usada para comunicação com o banco de dados. No projeto, utiliza-se o Entity Framework. |

### 1.3 Metodologia de elicitação

Os requisitos do sistema foram definidos a partir da análise do problema, considerando situações reais de acompanhamento de saúde. Para isso, foram utilizadas algumas abordagens, como:

- Levantamento de necessidades com base no contexto do problema;
- Criação de histórias de usuário para representar as funcionalidades;
- Revisões no processo para ajustar e melhorar os requisitos.

Essas atividades foram realizadas durante a fase inicial do projeto, ajudando a construir uma base para o desenvolvimento.

### 1.4 Referência ao Documento de Visão

Este documento está relacionado ao Documento de Visão do sistema Elo de Cuidado, onde estão descritos o objetivo da aplicação, o público-alvo e as principais ideias do projeto. Ele serve como referência para garantir que os requisitos aqui estejam alinhados com o propósito do sistema.

---

## 2. Visão geral dos requisitos funcionais

Para este projeto, foi escolhida a abordagem de Histórias de Usuário, pois ela facilita descrever o sistema a partir do ponto de vista de quem realmente vai utilizá-lo. De forma geral, o sistema foi pensado para apoiar o acompanhamento de saúde de maneira colaborativa. Por isso, as principais funcionalidades envolvem:

- Criação e gerenciamento de workspaces;
- Cadastro e autenticação de usuários;
- Entrada de novos membros por meio de código de convite;
- Registro, edição e exclusão de observações no diário;
- Visualização do histórico de registros;
- Geração de relatórios em PDF;
- Controle de acesso conforme o tipo de usuário;
- Registro de ações importantes para fins de auditoria.

Essas funcionalidades estão diretamente ligadas ao objetivo principal do sistema, que é centralizar as informações de saúde e facilitar a comunicação entre as pessoas envolvidas no cuidado. As funcionalidades mais importantes, como login, criação de workspace e registro de entradas, foram priorizadas, pois são essenciais para o funcionamento básico do sistema.

| ID | Título | Valor de Negócio | Prioridade (MoSCoW) | Estimativa | Dependências |
|----|--------|-----------------|---------------------|------------|--------------|
| HU-01 | Criar workspace | Alto | Must Have | Médio | — |
| HU-02 | Cadastrar e autenticar usuário | Alto | Must Have | Pequeno | — |
| HU-03 | Entrar por convite | Alto | Must Have | Pequeno | HU-01 |
| HU-04 | Registrar entrada no diário | Alto | Must Have | Médio | HU-01 |
| HU-05 | Solicitar exclusão de dados (LGPD) | Alto | Must Have | Médio | HU-02 |
| HU-06 | Editar registro | Alto | Must Have | Médio | HU-04 |
| HU-07 | Excluir registro | Alto | Should Have | Pequeno | HU-04 |
| HU-08 | Visualizar histórico | Alto | Should Have | Médio | HU-04 |
| HU-09 | Gerar PDF | Médio | Should Have | Grande | HU-04 |
| HU-10 | Redefinir senha de membro | Médio | Should Have | Pequeno | HU-02 |
| HU-11 | Registrar observações como sujeito | Médio | Could Have | Pequeno | HU-01 |
| HU-12 | Criar workspace pessoal | Médio | Could Have | Médio | HU-02 |

---

## 3. Especificação dos requisitos funcionais

---

### HU-01 — Criar workspace
**Responsável:** Jair Ramos

**Descrição:**
HISTÓRIA: Criação do espaço colaborativo de acompanhamento de saúde.
SENDO um usuário autenticado no sistema,
POSSO criar um workspace de cuidado preenchendo as informações sobre o espaço e o sujeito acompanhado,
PARA iniciar o acompanhamento de saúde de uma pessoa de forma centralizada, organizada e acessível a todos os membros envolvidos no cuidado.

**Cenário 1: Criação com sucesso**
DADO que estou autenticado no sistema e visualizo o painel "Meus Workspaces"
E clico no botão "+ Novo Workspace" no canto superior direito
E o modal de criação é exibido com o formulário em branco
E preencho o campo "Nome do Workspace" com "Cuidados do Sr. João"
E preencho "Nome Completo do Sujeito" com "João Carlos Pereira" e a idade
QUANDO clico no botão "Criar Workspace"
ENTÃO o sistema cria o workspace com os dados informados
E me define automaticamente como administrador do workspace recém-criado
E fecha o modal e redireciona para a tela interna do workspace, exibindo o painel de registros vazio com a mensagem "Nenhuma entrada ainda. Clique em + Nova Entrada para começar."
E exibe uma notificação de sucesso verde no topo da tela: "Workspace criado com sucesso!"

**Cenário 2: Definição do sujeito acompanhado**
DADO que estou no formulário de criação de workspace
QUANDO preencho o nome do sujeito e clico no botão "Criar Workspace"
ENTÃO o sistema registra o sujeito como um participante especial do workspace, identificando-o internamente como a pessoa cujo estado de saúde será acompanhado, diferenciando-o dos demais membros que apenas colaboram com os registros
E o nome do sujeito aparece destacado no topo do painel interno do workspace com o ícone de pessoa acompanhada (ícone de coração) ao lado
E o sujeito NÃO recebe convite automático, ele só acessa se o administrador gerar um código de convite separadamente (conforme HU-03)

**Cenário 3: Dados incompletos**
DADO que estou autenticado e abri o modal de criação de workspace
E preencho apenas o "Nome do Workspace" e deixo "Nome do Sujeito" em branco
QUANDO clico no botão "Criar Workspace"
ENTÃO o sistema impede a criação e mantém o modal aberto
E destaca os campos pendentes com borda vermelha (#D32F2F) e exibe abaixo de cada campo a mensagem: "Este campo é obrigatório."
E o foco do cursor é movido automaticamente para o primeiro campo pendente

**Cenário 4: Nome do Workspace já existente para o mesmo usuário**
DADO que já possuo um workspace chamado "Cuidados do Sr. João"
E abro o modal de criação e preencho novamente o nome "Cuidados do Sr. João" com dados diferentes
QUANDO clico em "Criar Workspace"
ENTÃO o sistema permite a criação, pois workspaces com nomes iguais são permitidos desde que pertençam ao mesmo administrador
E os dois workspaces aparecem listados separadamente na tela inicial, identificados pela data de criação

**Cenário 5: Cancelamento da criação**
DADO que estou com o modal de criação aberto e parcialmente preenchido
QUANDO clico no botão "Cancelar" ou no ícone "X" no canto superior direito do modal
ENTÃO o sistema fecha o modal sem salvar nenhum dado
E nenhum workspace é criado
E o painel "Meus Workspaces" permanece inalterado

**Regras de Negócio Vinculadas:** RN-001 (Administrador do Workspace), RN-002 (Sujeito Acompanhado), RN-013.

---

### HU-02 — Cadastrar e autenticar usuário
**Responsável:** Ludmila Alves

**Descrição:**
HISTÓRIA: Acesso seguro ao sistema por meio de cadastro e login.
SENDO uma pessoa que deseja utilizar o sistema Elo de Cuidado,
POSSO me cadastrar informando meus dados pessoais e criar uma senha, e em seguida realizar login com e-mail e senha,
PARA acessar o sistema de forma segura e gerenciar os workspaces dos quais faço parte.

**Cenário 1: Cadastro com sucesso**
DADO que estou na tela de boas-vindas e clico em "Criar Conta"
E a tela de cadastro é exibida
E preencho "Nome Completo" com "Ana Paula Ferreira"
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "Senha@2026", a barra de força exibe "Forte" em verde
E preencho "Confirmar Senha" com "Senha@2026"
QUANDO clico no botão "Cadastrar"
ENTÃO o sistema valida os dados, cria minha conta e gera um token JWT de autenticação
E redireciona para a tela inicial (painel "Meus Workspaces") que exibe a mensagem: "Bem-vinda(o), Ana Paula! Crie seu primeiro workspace para começar."

**Cenário 2: Login com sucesso**
DADO que estou na tela de boas-vindas e clico em "Já tenho uma conta — Entrar"
E a tela de login é exibida
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "Senha@2026"
QUANDO clico no botão "Entrar"
ENTÃO o sistema autentica meu acesso via token JWT e armazena o token na sessão do navegador
E redireciona para a tela inicial exibindo a lista de workspaces dos quais faço parte

**Cenário 3: Senha incorreta**
DADO que estou na tela de login
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "senhaErrada123"
QUANDO clico em "Entrar"
ENTÃO o sistema exibe a mensagem de erro em vermelho abaixo do campo Senha: "E-mail ou senha incorretos. Verifique seus dados e tente novamente."
E o campo Senha é esvaziado automaticamente e recebe o foco para nova digitação
E a conta não é bloqueada nesta tentativa; após 5 tentativas consecutivas com falha, o login é bloqueado por 30 minutos com o timer resetado a cada nova tentativa durante o bloqueio, e o sistema exibe: "Muitas tentativas incorretas. Tente novamente em 30 minutos."

**Cenário 4: Campos obrigatórios em branco no cadastro ou login**
DADO que estou na tela de cadastro ou de login
E deixo um ou mais campos obrigatórios sem preencher
QUANDO clico no botão "Cadastrar" ou "Entrar"
ENTÃO o sistema bloqueia o envio do formulário sem fazer requisição ao servidor
E destaca os campos vazios com borda vermelha e exibe abaixo de cada um: "Este campo é obrigatório."

**Cenário 5: Senhas não coincidem no cadastro**
DADO que estou na tela de cadastro
E preencho "Senha" com "Senha@2026"
E preencho "Confirmar Senha" com "Senha@2025"
QUANDO clico no botão "Cadastrar"
ENTÃO o sistema exibe a mensagem em vermelho abaixo do campo "Confirmar Senha": "As senhas não coincidem. Por favor, verifique."
E ambos os campos de senha são destacados com borda vermelha
E a conta não é criada

**Cenário 6: E-mail já cadastrado**
DADO que estou na tela de cadastro
E preencho todos os campos corretamente com um e-mail que já está vinculado a uma conta existente
QUANDO clico em "Cadastrar"
ENTÃO o sistema exibe a mensagem em vermelho abaixo do campo E-mail: "Este e-mail já está em uso. Faça login ou recupere sua senha."
E o campo E-mail é destacado com borda vermelha
E nenhuma nova conta é criada

**Cenário 7: Formato de e-mail inválido**
DADO que estou na tela de cadastro ou login
E preencho o campo E-mail com um valor em formato inválido, como "anaemail.com" ou "ana@"
QUANDO clico fora do campo (evento blur) ou tento submeter o formulário
ENTÃO o sistema exibe a mensagem em vermelho abaixo do campo: "Informe um endereço de e-mail válido."
E o campo é destacado com borda vermelha

**Regras de Negócio Vinculadas:** RN-013 (Autenticação Obrigatória), RN-009 (Recuperação de Senha).

---

### HU-03 — Entrar por convite
**Responsável:** Anna Júlia

**Descrição:**
HISTÓRIA: Ingresso em workspace de cuidado mediante código de convite.
SENDO usuário autenticado no sistema,
POSSO inserir um código de convite gerado pelo administrador para ingressar em um workspace existente,
PARA participar do acompanhamento colaborativo de saúde do sujeito, com acesso aos registros e ao histórico do workspace.

**Cenário 1: Ingresso com código válido**
DADO que estou autenticado no sistema e recebi o código "ELC-38XZ" do administrador do workspace "Cuidados da Vovó Rosa"
E clico no botão "+ Entrar com Convite" na tela inicial
E o modal de convite é exibido
E preencho o campo "Código de Convite" com "ELC-38XZ"
QUANDO clico em "Confirmar"
ENTÃO o sistema valida o código, confirma que está dentro do prazo de 1 hora e me adiciona ao workspace como membro com papel padrão
E fecha o modal e exibe a notificação em verde: "Você foi adicionado ao workspace Cuidados da Vovó Rosa!"
E o workspace "Cuidados da Vovó Rosa" aparece imediatamente na minha lista de workspaces na tela inicial
E sou redirecionado para a tela interna do workspace

**Cenário 2: Código expirado (prazo de 1h vencido)**
DADO que recebi um código de convite que foi gerado há mais de 1 hora
E abro o modal de convite e insiro o código expirado
QUANDO clico em "Confirmar"
ENTÃO o sistema exibe a mensagem de erro em laranja dentro do modal: "Este código de convite expirou. Solicite um novo código ao administrador do workspace."
E o campo de código é destacado com borda laranja
E o ingresso no workspace não é realizado

**Cenário 3: Código inexistente ou com erro de digitação**
DADO que estou no modal de convite
E insiro um código que não existe na base de dados, como "ZZZ-9999"
QUANDO clico em "Confirmar"
ENTÃO o sistema exibe a mensagem de erro em vermelho: "Código inválido. Verifique se o código foi digitado corretamente e tente novamente."
E o campo de código é destacado com borda vermelha

**Cenário 4: Usuário já é membro do workspace**
DADO que já faço parte do workspace "Cuidados da Vovó Rosa"
E insiro um código de convite válido para esse mesmo workspace
QUANDO clico em "Confirmar"
ENTÃO o sistema exibe a mensagem informativa em azul: "Você já é membro deste workspace."
E meu vínculo com o workspace não é duplicado
E o modal é fechado e sou redirecionado para a tela interna do workspace

**Cenário 5: Campo de código em branco**
DADO que o modal de convite está aberto
QUANDO deixo o campo "Código de Convite" vazio e clico em "Confirmar"
ENTÃO o sistema bloqueia a submissão e exibe abaixo do campo: "Este campo é obrigatório."
E nenhuma requisição é enviada ao servidor

**Regras de Negócio Vinculadas:** RN-004 (Acesso por Convite), RN-005 (Validade do Código de Convite), RN-001 (Administrador do Workspace), RN-003 (Participação em Múltiplos Workspaces).

### HU-04 — Registrar entrada no diário
**Responsável:** Ana Júlia

**Descrição:**
HISTÓRIA: Criação de observações de saúde no diário colaborativo do workspace.
SENDO membro de um workspace,
POSSO registrar uma observação de saúde no diário do workspace, preenchendo categoria, descrição e data do ocorrido,
PARA manter o histórico de saúde do sujeito acompanhado sempre atualizado, preciso e acessível a todos os membros envolvidos no cuidado.

**Cenário 1: Registro com sucesso**
DADO que estou autenticado, faço parte do workspace "Cuidados da Vovó Rosa" e estou na tela interna do workspace
E clico no botão "+ Nova Entrada" no canto superior direito do painel de registros
E o modal de nova entrada é exibido
E seleciono "Medicação" no campo Categoria
E preencho "Título" com "Administração de insulina dose matinal"
E preencho "Descrição" com "Aplicado 10 UI de insulina regular no abdômen esquerdo às 08h00. Sem reações adversas observadas."
E o campo "Data e Hora" já está preenchido com o momento atual
QUANDO clico em "Salvar Entrada"
ENTÃO o sistema salva o registro vinculando-o ao meu usuário como autor e registra o timestamp exato de criação
E fecha o modal e exibe a notificação verde no topo: "Entrada registrada com sucesso!"
E o novo card aparece imediatamente no topo do painel do histórico, exibindo: tag verde "Medicação", título, meu nome como autor, a data/hora do ocorrido e os primeiros 100 caracteres da descrição com "... ver mais"

**Cenário 2: Campos obrigatórios não preenchidos**
DADO que estou no modal de nova entrada
E seleciono a Categoria, mas deixo os campos Título e Descrição em branco
QUANDO clico em "Salvar Entrada"
ENTÃO o sistema impede o salvamento e mantém o modal aberto
E destaca os campos Título e Descrição com borda vermelha
E exibe abaixo de cada campo pendente: "Este campo é obrigatório."

**Cenário 3: Associação automática ao autor e timestamp**
DADO que estou autenticado como "Carlos Silva" e registro uma nova entrada
QUANDO o sistema salva o registro
ENTÃO o sistema registra automaticamente meu usuário como autor da entrada, sem que eu precise preencher esse campo manualmente, vinculando o registro ao meu perfil (identificado internamente pelo meu ID de usuário)
E o sistema registra automaticamente a data e hora exata do servidor no momento em que o salvamento ocorreu, garantindo que o horário seja confiável e não dependa do relógio do dispositivo do usuário
E o card no histórico exibe meu nome "Carlos Silva" e o horário em que o registro foi criado
E essas informações de autoria e horário não podem ser editadas manualmente por nenhum membro, garantindo a integridade e rastreabilidade do histórico

**Cenário 4: Seleção de categoria**
DADO que estou registrando uma entrada e seleciono a categoria "Consulta Médica"
QUANDO salvo a entrada
ENTÃO o sistema persiste a entrada com a categoria "Consulta Médica"
E o card no histórico exibe uma tag colorida azul com o texto "Consulta Médica" no canto superior esquerdo
E o filtro de categoria no histórico (HU-08) passa a listar esta entrada ao selecionar "Consulta Médica"

**Regras de Negócio Vinculadas:** RN-013 (Autenticação Obrigatória).

---

### HU-05 — Solicitar exclusão de dados (LGPD)
**Responsável:** Jair Ramos

**Descrição:**
HISTÓRIA: Exercício do direito ao esquecimento conforme a Lei Geral de Proteção de Dados.
SENDO usuário cadastrado no sistema,
POSSO solicitar a exclusão completa e irreversível de todos os meus dados pessoais,
PARA exercer meu direito à privacidade e ao esquecimento conforme a LGPD (Lei nº 13.709/2018), tendo a garantia de que nenhum dado pessoal meu permanecerá armazenado nos servidores do sistema.

**Cenário 1: Exclusão solicitada e confirmada com sucesso**
DADO que estou autenticado, acesso "Minha Conta" > "Privacidade e Dados"
E clico no botão vermelho "Solicitar Exclusão da Minha Conta e Dados"
E o modal de confirmação — Etapa 1 — exibe a mensagem: "Atenção: Esta ação é permanente e irreversível. Todos os seus dados pessoais, registros de autoria e vínculos com workspaces serão removidos definitivamente do sistema."
E clico no botão vermelho "Confirmar Exclusão Definitiva"
QUANDO o modal de confirmação — Etapa 2 — exibe: "Tem certeza absoluta? Não será possível desfazer esta ação." com os botões "Sim, excluir tudo" (vermelho) e "Cancelar" (cinza)
ENTÃO o sistema remove todos os meus dados pessoais (nome, e-mail, senha), registros de autoria e vínculos de workspace de forma irreversível no banco de dados
E encerra minha sessão imediatamente e invalida o token JWT
E redireciona para a tela de boas-vindas exibindo a mensagem: "Sua conta e todos os dados associados foram removidos com sucesso. Obrigado por usar o Elo de Cuidado."

**Cenário 2: Cancelamento da solicitação**
DADO que o modal de confirmação está aberto (Etapa 1 ou Etapa 2)
QUANDO clico em "Cancelar" ou no ícone "X" do modal
ENTÃO o sistema fecha o modal sem realizar nenhuma alteração
E o usuário retorna para a tela "Privacidade e Dados"

**Cenário 3: Usuário é administrador de workspace ativo**
DADO que estou autenticado como administrador do workspace "Cuidados da Vovó Rosa", que possui outros 3 membros ativos
E acesso o fluxo de exclusão de conta e chego ao modal de confirmação, Etapa 1
QUANDO o sistema verifica meu vínculo como administrador de workspace ativo
ENTÃO o sistema interrompe o fluxo antes de prosseguir e exibe o aviso em laranja: "Você é administrador de um ou mais workspaces com membros ativos: Cuidados da Vovó Rosa (3 membros). Transfira a administração para outro membro antes de prosseguir com a exclusão da conta."
E exibe o botão "Ir para Gerenciar Membros" que redireciona para a tela de configurações do workspace
E a exclusão da conta permanece bloqueada até que a transferência seja concluída

**Regras de Negócio Vinculadas:** RN-011 (Direito ao Esquecimento LGPD), RN-012 (Exclusão de Workspace), RN-001 (Administrador do Workspace).

---

### HU-06 — Editar registro
**Responsável:** Dérick Rangel

**Descrição:**
HISTÓRIA: Correção de informações em entradas do diário de saúde.
SENDO autor de um registro no diário,
POSSO editar o conteúdo da minha entrada alterando os campos de categoria, título e descrição,
PARA corrigir informações registradas de forma incorreta sem precisar excluir e recriar o registro, mantendo o histórico consistente.

**Cenário 1: Edição com sucesso**
DADO que estou autenticado como "Carlos Silva" e visualizo no histórico um registro de minha autoria sobre "Administração de insulina"
E clico no ícone de lápis no canto superior direito do card
E o modal "Editar Entrada" é exibido com todos os campos pré-preenchidos
E altero o campo "Descrição" para adicionar: "Glicemia pré-dose: 180 mg/dL."
QUANDO clico no botão "Salvar Alterações"
ENTÃO o sistema substitui o conteúdo anterior pelo novo conteúdo
E o sistema registra automaticamente a data e hora exata do servidor no momento em que a edição foi salva, garantindo que o horário da alteração seja confiável e não dependa do relógio do dispositivo do usuário
E o card no histórico passa a exibir a tag cinza "Editado em [data/hora]" abaixo do nome do autor, indicando visualmente para todos os membros que aquele registro foi modificado após sua criação original
E a ação é registrada automaticamente no registro de auditoria do sistema com as informações: nome do usuário responsável pela edição ("Carlos Silva"), o tipo de ação realizada (edição de registro), a identificação do registro alterado e o momento exato em que a alteração ocorreu, permitindo rastrear quem alterou o quê e quando
E o sistema exibe uma notificação azul no topo da tela: "Registro atualizado com sucesso!"

**Cenário 2: Tentativa de edição por outro membro**
DADO que estou autenticado como "Maria Souza" e visualizo no histórico um registro cuja autoria pertence a "Carlos Silva"
QUANDO visualizo o card desse registro
ENTÃO o ícone de lápis não é exibido no card para mim, pois o sistema reconhece que não sou a autora do registro e, portanto, não tenho permissão para editá-lo
E caso eu tente forçar o acesso à edição desse registro por outros meios, como manipulando diretamente o endereço da requisição no navegador, o sistema bloqueia a tentativa e retorna uma resposta de acesso negado (erro 403), exibindo a mensagem: "Você não tem permissão para editar este registro."
E nenhuma alteração é realizada no conteúdo do registro, garantindo que apenas o autor original possa modificar suas próprias entradas

**Cenário 3: Campos obrigatórios vazios após edição**
DADO que estou no modal "Editar Entrada" com os campos pré-preenchidos
E apago completamente o conteúdo do campo "Título", deixando-o em branco
QUANDO clico em "Salvar Alterações"
ENTÃO o sistema impede o salvamento e mantém o modal aberto
E destaca o campo "Título" com borda vermelha e exibe: "Este campo não pode ficar vazio."

**Cenário 4: Cancelamento da edição**
DADO que estou no modal "Editar Entrada" e realizei alterações nos campos
QUANDO clico em "Cancelar" ou no ícone "X" do modal
ENTÃO o sistema exibe um alerta de confirmação: "Deseja descartar as alterações? As modificações não salvas serão perdidas."
E se o usuário confirmar "Descartar", o modal é fechado e o registro permanece com o conteúdo original
E se o usuário clicar em "Continuar Editando", o modal permanece aberto com as alterações não salvas

**Regras de Negócio Vinculadas:** RN-008 (Edição de Registros), RN-010 (Registro de Auditoria).

---

### HU-07 — Excluir registro
**Responsável:** Jair Ramos

**Descrição:**
HISTÓRIA: Remoção de entradas indevidas ou equivocadas do diário de saúde.
SENDO autor de uma entrada ou administrador do workspace,
POSSO excluir um registro do diário mediante confirmação,
PARA manter a confiabilidade e a relevância do histórico de saúde do sujeito, removendo entradas duplicadas, incorretas ou registradas por engano.

**Cenário 1: Exclusão pelo autor com sucesso**
DADO que estou autenticado como "Carlos Silva" e visualizo no histórico um registro de minha autoria
E clico no ícone de lixeira no canto superior direito do card
E o modal de confirmação é exibido com a mensagem "Tem certeza de que deseja excluir este registro? Esta ação não poderá ser desfeita."
QUANDO clico em "Excluir Registro"
ENTÃO o sistema marca o registro como excluído, registrando automaticamente a data e hora exata do servidor no momento da exclusão, garantindo que o horário seja confiável e rastreável
E o card desaparece imediatamente do painel do histórico visível para todos os membros
E exibe a notificação: "Registro excluído com sucesso."

**Cenário 2: Exclusão pelo administrador**
DADO que estou autenticado como administrador do workspace e visualizo no histórico um registro de autoria de outro membro
E o ícone de lixeira é exibido no card para mim, pois o sistema reconhece que sou administrador do workspace e tenho permissão para excluir registros de qualquer membro
QUANDO clico no ícone, confirmo no modal e clico em "Excluir Registro"
ENTÃO o sistema marca o registro como excluído, registrando automaticamente a data e hora exata do servidor no momento da exclusão, da mesma forma que ocorre quando o próprio autor exclui seu registro
E o sistema registra automaticamente no histórico de auditoria as seguintes informações: meu nome como responsável pela exclusão, a identificação do registro removido, o nome do autor original do registro e o momento exato em que a exclusão ocorreu, garantindo total rastreabilidade de quem excluiu o quê e quando
E o card desaparece do histórico para todos os membros
E exibe a notificação: "Registro excluído pelo administrador."

**Cenário 3: Tentativa por membro sem permissão**
DADO que estou autenticado como membro comum e não sou autor do registro nem administrador
QUANDO inspeciono o card do registro
ENTÃO o ícone de lixeira não é exibido no card para mim, pois o sistema reconhece que não tenho permissão para excluir registros de outros membros
E caso eu tente forçar o acesso à exclusão desse registro por outros meios, como manipulando diretamente o endereço da requisição no navegador, o sistema bloqueia a tentativa e retorna uma resposta de acesso negado, exibindo a mensagem: "Você não tem permissão para excluir este registro."
E nenhuma alteração é realizada no registro, garantindo que apenas o autor original ou o administrador do workspace possam excluir entradas do diário

**Cenário 4: Cancelamento da exclusão**
DADO que o modal de confirmação de exclusão está aberto
QUANDO clico em "Cancelar" ou no "X" do modal
ENTÃO o sistema fecha o modal sem realizar nenhuma alteração
E o registro permanece visível no histórico com todos os seus dados intactos

**Regras de Negócio Vinculadas:** RN-006 (Exclusão Lógica de Registros), RN-007 (Permissão de Exclusão de Registros), RN-010 (Registro de Auditoria).

---

### HU-08 — Visualizar histórico
**Responsável:** Letícia Rodrigues

**Descrição:**
HISTÓRIA: Consulta ao diário colaborativo de saúde do sujeito acompanhado.
SENDO membro de um workspace,
POSSO visualizar o histórico completo de todas as entradas do diário, aplicando filtros por categoria e autor,
PARA acompanhar a evolução do estado de saúde do sujeito ao longo do tempo e localizar informações específicas com rapidez.

**Cenário 1: Histórico com registros**
DADO que estou autenticado, faço parte do workspace "Cuidados da Vovó Rosa" e o workspace possui 12 registros ativos
QUANDO clico na aba "Histórico" na barra lateral
ENTÃO o sistema carrega e exibe os 12 cards em ordem do mais recente para o mais antigo
E o contador exibe "Exibindo 12 de 12 registros"
E registros com status "deleted" NÃO aparecem na listagem

**Cenário 2: Histórico vazio**
DADO que faço parte de um workspace que não possui nenhum registro ativo no diário
QUANDO acesso a aba "Histórico"
ENTÃO o sistema exibe a ilustração de diário vazio com a mensagem: "Nenhuma entrada registrada ainda. Clique em + Nova Entrada para começar o acompanhamento."
E o botão "+ Nova Entrada" é exibido em destaque verde abaixo da mensagem

**Cenário 3: Filtro por categoria aplicado**
DADO que estou na tela de histórico com 12 registros de categorias variadas
QUANDO seleciono "Medicação" no dropdown de Categoria
ENTÃO o sistema recarrega a lista exibindo apenas os registros com categoria "Medicação"
E o contador é atualizado para "Exibindo X de 12 registros" mostrando apenas os de Medicação
E as demais categorias ficam ocultas sem que nenhuma mensagem de erro seja exibida

**Cenário 4: Filtro por autor aplicado**
DADO que estou na tela de histórico com registros de múltiplos autores
QUANDO seleciono "Carlos Silva" no dropdown de Autor
ENTÃO o sistema exibe apenas os registros criados por "Carlos Silva"
E o contador é atualizado corretamente

**Regras de Negócio Vinculadas:** RN-006 (Exclusão Lógica, registros com status "deleted" não aparecem), RN-013 (Autenticação Obrigatória).

---

### HU-09 — Gerar relatório em PDF
**Responsável:** Maria Sabrina Pinho

**Descrição:**
HISTÓRIA: Exportação do histórico de saúde para compartilhamento com profissionais externos.
SENDO membro do workspace,
POSSO gerar um relatório em PDF do histórico de registros, definindo período e categorias a incluir,
PARA compartilhar informações de saúde do sujeito com médicos, fisioterapeutas ou familiares que não têm acesso ao sistema, de forma organizada e legível.

**Cenário 1: Geração com sucesso**
DADO que estou na tela de histórico com registros disponíveis
E clico em "Exportar PDF" e o painel de configuração desliza pela direita da tela
E defino o período de 01/04/2026 até 10/04/2026, mantenho todas as categorias marcadas e ativo a opção "Incluir descrição completa"
QUANDO clico em "Gerar e Baixar PDF"
ENTÃO o sistema exibe uma animação de carregamento com a mensagem "Gerando relatório..." no botão, indicando que o arquivo está sendo preparado
E em no máximo 10 segundos, o download do arquivo PDF é iniciado automaticamente no navegador, com o nome gerado automaticamente incluindo o nome do workspace e o período selecionado, por exemplo: "EloDeCuidado_CuidadosDaVovóRosa_01-04-2026_10-04-2026.pdf"
E o PDF contém: capa com nome do workspace, nome do sujeito e período; lista de registros com tag de categoria, título, autor, data/hora do ocorrido e descrição completa; rodapé com data de geração do relatório

**Cenário 2: Workspace sem registros**
DADO que estou no painel de configuração do relatório e defino um período específico, desmarcando todas as categorias exceto "Consulta"
E no período selecionado não há nenhum registro com categoria "Consulta"
QUANDO clico em "Gerar e Baixar PDF"
ENTÃO o sistema exibe a mensagem dentro do painel de configuração: "Nenhum registro encontrado para os filtros selecionados. Ajuste o período ou as categorias e tente novamente."
E nenhum arquivo PDF é gerado
E o painel de configuração permanece aberto para que o usuário possa ajustar o período ou as categorias e tentar novamente, sem precisar reabrir o painel do zero

**Cenário 3: Campos de período obrigatórios em branco**
DADO que o painel de configuração está aberto
E apago o conteúdo do campo "De:" deixando-o em branco
QUANDO clico em "Gerar e Baixar PDF"
ENTÃO o sistema destaca o campo "De:" com borda vermelha e exibe: "Informe a data de início do período."
E nenhuma geração de PDF é iniciada

**Regras de Negócio Vinculadas:** RN-006 (Exclusão Lógica, registros deletados não aparecem no PDF), RN-013 (Autenticação Obrigatória).

---

### HU-10 — Redefinir senha de membro
**Responsável:** Jair Ramos

**Descrição:**
HISTÓRIA: Recuperação de acesso ao sistema por perda de senha.
SENDO um administrador de workspace,
POSSO redefinir a senha de qualquer membro do meu workspace,
PARA recuperar o acesso ao sistema sem depender de suporte técnico externo.

**Cenário 1: Redefinição pelo administrador com sucesso**
DADO que estou autenticado como administrador do workspace
E acesso "Configurações do Workspace" > aba "Membros"
E localizo o membro "Fernanda Lima" na lista e clico em "..." > "Redefinir Senha"
QUANDO clico em "Enviar Link"
ENTÃO o sistema envia um e-mail de redefinição para o endereço cadastrado de Fernanda Lima, com link temporário válido por 1 hora
E o modal é fechado e a notificação azul é exibida: "Link de redefinição enviado para fernanda.lima@email.com."

**Cenário 2: Acesso ao link de redefinição válido**
DADO que sou o membro "Fernanda Lima" e recebi o e-mail de redefinição enviado pelo administrador, com o link válido por 1 hora
QUANDO clico no link dentro do prazo de 1 hora
ENTÃO o sistema abre a tela "Criar Nova Senha" com os campos: "Nova senha" e "Confirmar nova senha"
E preencho ambos os campos com a nova senha "NovaSenha@2026" e clico em "Salvar Nova Senha"
E o sistema atualiza minha senha, invalida o link de redefinição e invalida todas as sessões ativas anteriores
E redireciona para a tela de login com a mensagem verde: "Senha atualizada com sucesso! Faça login com sua nova senha."

**Cenário 3: Link de redefinição expirado**
DADO que recebi o link de redefinição, mas o acesso ocorre após 1 hora de sua geração, ou o link já foi utilizado anteriormente
QUANDO clico no link
ENTÃO o sistema exibe a tela de erro: "Este link expirou ou já foi utilizado. Por segurança, cada link de redefinição é válido por 1 hora e para um único uso."
E exibe o botão "Solicitar Novo Link" que redireciona para a tela "Recuperar Senha"

**Regras de Negócio Vinculadas:** RN-009 (Recuperação de Senha).

---

### HU-11 — Registrar observações como sujeito
**Responsável:** Letícia Rodrigues

**Descrição:**
HISTÓRIA: Participação ativa do sujeito no próprio acompanhamento de saúde.
SENDO sujeito acompanhado em um workspace,
POSSO registrar minhas próprias observações sobre meu estado de saúde, usando o mesmo formulário de entrada disponível aos demais membros,
PARA contribuir ativamente com o histórico colaborativo a partir da minha perspectiva pessoal, permitindo que meus cuidadores tenham acesso às minhas próprias percepções sobre minha saúde.

**Cenário 1: Registro com sucesso pelo sujeito**
DADO que estou autenticado como "Vovó Rosa" no workspace "Cuidados da Vovó Rosa"
E acesso a tela interna do workspace e visualizo o botão "+ Nova Entrada" disponível para mim
E clico em "+ Nova Entrada"
E o modal de nova entrada é exibido com os mesmos campos: Categoria, Título, Descrição e Data/Hora
E seleciono "Humor / Estado Emocional", preencho Título com "Me sinto bem hoje" e Descrição com "Acordei sem dores e com boa disposição para as atividades."
QUANDO clico em "Salvar Entrada"
ENTÃO o sistema salva a entrada associada ao meu perfil como autora, registrando que essa observação partiu da perspectiva da própria pessoa acompanhada
E o card no histórico é exibido com uma borda dourada e a identificação "Perspectiva do Sujeito", diferenciando visualmente para todos os membros que essa entrada foi feita pela própria Vovó Rosa e não por um cuidador ou familiar
E todos os membros do workspace visualizam minha entrada no histórico, podendo acompanhar minha perspectiva sobre meu próprio estado de saúde

**Cenário 2: Campos obrigatórios não preenchidos**
DADO que sou o sujeito acompanhado e estou no formulário de nova entrada
E deixo o campo "Descrição" em branco
QUANDO clico em "Salvar Entrada"
ENTÃO o sistema bloqueia o salvamento e destaca o campo "Descrição" com borda vermelha: "Este campo é obrigatório."
E a validação é idêntica à aplicada para os demais membros (HU-04, Cenário 2)

**Cenário 3: Edição e exclusão das próprias entradas pelo sujeito**
DADO que sou o sujeito acompanhado e visualizo no histórico uma entrada de minha autoria
QUANDO visualizo o card
ENTÃO o ícone de lápis e o ícone de lixeira são exibidos no card, pois sou o autor
E posso editar e excluir minhas próprias entradas seguindo os mesmos fluxos das HU-06 e HU-07

**Regras de Negócio Vinculadas:** RN-002 (Sujeito Acompanhado — flag is_subject), RN-013 (Autenticação Obrigatória).

---

### HU-12 — Criar workspace pessoal
**Responsável:** Ludmila Alves

**Descrição:**
HISTÓRIA: Autoacompanhamento individual de saúde.
SENDO usuário que deseja acompanhar sua própria saúde,
POSSO criar um workspace onde sou simultaneamente administrador e sujeito acompanhado,
PARA registrar e organizar informações sobre meu próprio estado de saúde ao longo do tempo, podendo eventualmente convidar pessoas de confiança (familiares, médicos) para acompanharem meu histórico.

**Cenário 1: Criação do workspace pessoal com sucesso**
DADO que estou autenticado como "Ana Paula Ferreira" e abro o modal "+ Novo Workspace"
E seleciono a opção "Para mim mesmo (Workspace Pessoal)", indicando que desejo criar um espaço para acompanhar minha própria saúde
E o campo "Nome do Sujeito" é automaticamente preenchido com meu próprio nome "Ana Paula Ferreira" e bloqueado para edição, pois nesse tipo de workspace eu sou a pessoa acompanhada
E preencho o campo "Nome do Workspace" com "Meu Diário de Saúde"
QUANDO clico em "Criar Workspace"
ENTÃO o sistema cria o workspace "Meu Diário de Saúde" e me define como administrador
E o sistema me registra também como a pessoa acompanhada do workspace, ou seja, sou simultaneamente a responsável pelo espaço e a pessoa cujo histórico de saúde será registrado nele
E redireciona para a tela interna do workspace com a mensagem: "Workspace pessoal criado! Você é o administrador e o sujeito acompanhado deste espaço."

**Cenário 2: Compartilhamento com outro usuário**
DADO que sou administrador e sujeito do workspace pessoal "Meu Diário de Saúde"
E acesso "Configurações do Workspace" > "Convidar Membro" e clico em "Gerar Código de Convite"
E compartilho o código "MDS-77AB" com minha médica
QUANDO a médica utiliza o código conforme o fluxo da HU-03
ENTÃO a médica ingressa no workspace como membro com papel padrão
E pode visualizar e registrar entradas sobre minha saúde
E o workspace passa a funcionar de forma colaborativa sem alterar meu papel de sujeito acompanhado

**Cenário 3: Tentativa de criar workspace pessoal sem preencher nome do workspace**
DADO que selecionei "Para mim mesmo" e o campo de sujeito foi preenchido automaticamente
E deixo o campo "Nome do Workspace" em branco
QUANDO clico em "Criar Workspace"
ENTÃO o sistema bloqueia a criação, destaca o campo "Nome do Workspace" com borda vermelha e exibe: "Este campo é obrigatório."
E o campo de sujeito permanece bloqueado e preenchido automaticamente

**Cenário 4: Visualização do workspace pessoal na lista da tela inicial**
DADO que criei o workspace pessoal "Meu Diário de Saúde"
QUANDO retorno para a tela inicial (painel "Meus Workspaces")
ENTÃO o workspace "Meu Diário de Saúde" aparece na lista com um ícone especial de pessoa (indicando que sou o sujeito)
E um badge "Workspace Pessoal" é exibido abaixo do nome do workspace para distingui-lo dos workspaces onde acompanho outras pessoas

**Regras de Negócio Vinculadas:** RN-001 (Administrador do Workspace), RN-002 (Sujeito Acompanhado), RN-003 (Participação em Múltiplos Workspaces).

---

## 4. Lista de Regras de Negócio

As regras de negócio a seguir expressam as políticas e restrições do sistema Elo de Cuidado, independentemente de fluxos de interface.

---

### RN-001 – Administrador do Workspace
**Descrição:** Ao criar um workspace, o usuário criador assume automaticamente o papel de administrador. Cada workspace possui exatamente um administrador responsável.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("ao criar um workspace, o sistema define automaticamente o usuário criador como administrador")
**Impacto:** HU-01, HU-03.

---

### RN-002 – Sujeito Acompanhado
**Descrição:** Cada workspace deve possuir exatamente um sujeito acompanhado, representado por um membro com a flag is_subject ativa.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("Permitir que o administrador do workspace realize o cadastro do idoso (sujeito acompanhado)")
**Impacto:** HU-01.

---

### RN-003 – Participação em Múltiplos Workspaces
**Descrição:** Um usuário pode participar de vários workspaces com a mesma conta, assumindo papéis diferentes em cada um.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("Permitir que um mesmo usuário esteja em vários workspaces ao mesmo tempo, podendo ter papéis diferentes em cada um").
**Impacto:** HU-03, HU-12.

---

### RN-004 – Acesso por Convite
**Descrição:** O acesso a um workspace ocorre exclusivamente por convite, por meio de código gerado pelo administrador com prazo de expiração de 1 hora.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("Permitir disponibilizar convites por código com prazo de expiração de 1 hora")
**Impacto:** HU-03.

---

### RN-005 – Validade do Código de Convite
**Descrição:** Códigos de convite expirados não podem ser utilizados. Um novo código deve ser gerado pelo administrador para substituí-lo.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("convites por código com prazo de expiração de 1 hora")
**Impacto:** HU-03.

---

### RN-006 – Exclusão Lógica de Registros
**Descrição:** Registros excluídos não são removidos fisicamente do banco de dados; recebem status `deleted` e timestamp de exclusão. O conteúdo original é preservado para fins de auditoria.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("Permitir a exclusão de entradas do diário, realizada pelo autor ou pelo administrador do workspace, mantendo a integridade do histórico geral")
**Impacto:** HU-07 e HU-08.

---

### RN-007 – Permissão de Exclusão de Registros
**Descrição:** Apenas o autor do registro ou o administrador do workspace podem excluir entradas do diário. Outros membros não possuem essa permissão.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("exclusão de entradas do diário, realizada pelo autor ou pelo administrador do workspace").
**Impacto:** HU-07.

---

### RN-008 – Edição de Registros
**Descrição:** A edição substitui o conteúdo anterior sem histórico de versões, registrando o status `edited` e o timestamp da alteração. Apenas o autor pode editar seu próprio registro.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("Permitir a edição de registros pelo próprio autor, com indicação de que o conteúdo foi alterado e registro do momento da mudança").
**Impacto:** HU-06.

---

### RN-009 – Recuperação de Senha
**Descrição:** Apenas administradores possuem recuperação de senha por iniciativa própria. Usuários comuns têm suas senhas redefinidas pelo administrador do workspace.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("Permitir a redefinição de senha de membros pelo administrador").
**Impacto:** HU-10.

---

### RN-010 – Registro de Auditoria
**Descrição:** Toda ação sensível — edição e exclusão de registros e remoção de membros — deve ser registrada na tabela AuditLog com identificação do usuário responsável, entidade afetada e timestamp da ação.
**Fonte/autoridade:** Seção 5.1 Necessidades e Funcionalidades ("Permitir o registro e rastreamento de ações relevantes no sistema, como edição e exclusão de registros e remoção de membros").
**Impacto:** HU-06, HU-07.

---

### RN-011 – Direito ao Esquecimento (LGPD)
**Descrição:** O sistema deve permitir a exclusão completa e irreversível dos dados de um usuário mediante solicitação. A operação não pode ser desfeita.
**Fonte/autoridade:** Seção 5.2 Requisitos Não Funcionais Preliminares — Privacidade (LGPD) / LGPD Lei nº 13.709/2018
**Impacto:** HU-05.

---

### RN-012 – Exclusão de Workspace
**Descrição:** Ao deletar um workspace ou quando o administrador sai sem transferir a administração, todos os dados associados são removidos permanentemente.
**Fonte/autoridade:** Seção 3.2 Declaração da Visão do Software (espaço colaborativo vinculado ao administrador responsável)
**Impacto:** HU-01 e HU-05.

---

### RN-013 – Autenticação Obrigatória
**Descrição:** O acesso ao sistema e aos dados dos workspaces só pode ser realizado por usuários autenticados. Requisições sem token válido são rejeitadas.
**Fonte/autoridade:** Seção 5.2 Requisitos Não Funcionais Preliminares, Segurança ("o sistema deve garantir que apenas usuários autorizados tenham acesso aos dados, utilizando autenticação por e-mail e senha").
**Impacto:** HU-02.

---

## 5. Lista de Requisitos Não Funcionais

---

### RNF-001 – Desempenho: Tempo de Resposta
- **Descrição:** O sistema deve responder às principais operações (login, criação de registro e visualização do histórico) em até 150 ms em condições normais de uso (até 100 usuários simultâneos).
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Testes via aba Network do navegador e chamadas via API (Swagger).
- **Critério de aceitação:** Pelo menos 90% das requisições devem ter tempo de resposta igual ou inferior a 150 ms.

---

### RNF-002 – Segurança: Controle de Acesso
- **Descrição:** O sistema deve garantir que usuários só acessem dados dos workspaces dos quais fazem parte, impedindo acessos não autorizados.
- **Classificação:** Segurança
- **Método de verificação:** Testes manuais de tentativa de acesso indevido e revisão de código dos endpoints.
- **Critério de aceitação:** Nenhum usuário consegue acessar dados de outro workspace sem permissão.

---

### RNF-003 – Segurança: Autenticação Obrigatória
- **Descrição:** O sistema deve exigir autenticação para acesso a qualquer funcionalidade ou dado sensível.
- **Classificação:** Segurança
- **Método de verificação:** Testes manuais tentando acessar rotas sem autenticação.
- **Critério de aceitação:** Todas as rotas protegidas retornam erro ao serem acessadas sem login.

---

### RNF-004 – Usabilidade: Facilidade de Uso
- **Descrição:** O sistema deve oferecer interface acessível para idosos, com botões de tamanho adequado, bom contraste de cores e navegação simplificada.
- **Classificação:** Usabilidade
- **Método de verificação:** Testes manuais com foco em acessibilidade visual e de navegação.
- **Critério de aceitação:** Todos os elementos interativos principais são acionáveis sem dificuldade e o contraste atende ao mínimo recomendado (WCAG AA).

---

### RNF-005 – Confiabilidade: Persistência de Dados
- **Descrição:** O sistema não deve perder registros confirmados, mesmo após reinicialização dos containers. O sistema deve realizar backups automáticos periódicos para garantir a recuperação dos dados em caso de falha.
- **Classificação:** Confiabilidade
- **Método de verificação:** Testes em ambiente Docker com reinicialização do sistema.
- **Critério de aceitação:** Todos os dados previamente salvos permanecem disponíveis após reinício. Backups são gerados automaticamente e permitem restauração dos dados.

---

### RNF-006 – Segurança: Auditoria de Ações
- **Descrição:** Toda ação sensível (edição, exclusão de registros e remoção de membros) deve ser registrada com usuário, ação e data/hora.
- **Classificação:** Segurança
- **Método de verificação:** Verificação direta na tabela de auditoria após execução das ações.
- **Critério de aceitação:** 100% das ações sensíveis realizadas possuem registro correspondente.

---

### RNF-007 – Manutenibilidade: Organização do Código
- **Descrição:** O sistema deve manter separação clara entre camadas (controller, service e repository), facilitando manutenção e evolução.
- **Classificação:** Manutenibilidade
- **Método de verificação:** Revisão de código durante pull requests.
- **Critério de aceitação:** Todas as funcionalidades seguem a separação de camadas definida.

---

### RNF-008 – Eficiência: Uso de Recursos
- **Descrição:** O sistema não deve apresentar vazamentos de memória durante uso contínuo de até 30 minutos.
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Monitoramento de uso de memória durante execução contínua.
- **Critério de aceitação:** Uso de memória permanece estável sem crescimento anormal.

---

### RNF-009 – Portabilidade: Ambiente Conteinerizado
- **Descrição:** O sistema deve ser executável em diferentes ambientes utilizando Docker.
- **Classificação:** Portabilidade
- **Método de verificação:** Execução do sistema em diferentes máquinas utilizando containers.
- **Critério de aceitação:** O sistema inicia e funciona corretamente em qualquer ambiente com Docker instalado.

---

### RNF-010 – Compatibilidade: Navegadores
- **Descrição:** O sistema deve funcionar corretamente nos principais navegadores modernos (Chrome, Edge e Firefox).
- **Classificação:** Compatibilidade
- **Método de verificação:** Testes manuais em diferentes navegadores.
- **Critério de aceitação:** Todas as funcionalidades principais operam sem erros nos navegadores testados.

---

### RNF-011 – Disponibilidade
- **Descrição:** O sistema deve estar disponível pelo menos 99,98% do tempo.
- **Classificação:** Confiabilidade
- **Método de verificação:** Monitoramento de uptime em ambiente de produção.
- **Critério de aceitação:** Tempo de indisponibilidade não ultrapassa aproximadamente 1h45min por ano.

---

### RNF-012 – Escalabilidade
- **Descrição:** O sistema deve suportar entre 100 e 1.000 usuários simultâneos sem perda de desempenho.
- **Classificação:** Eficiência de desempenho.
- **Método de verificação:** Testes de carga simulando 1.000 acessos simultâneos.
- **Critério de aceitação:** O sistema mantém tempo de resposta dentro do limite definido no RNF-001 com até 1.000 usuários simultâneos.

---

## 6. Declaração de uso ético e responsável de inteligência artificial

Durante a elaboração deste documento, foi utilizada a ferramenta ChatGPT (OpenAI) e Claude (Anthropic) como apoio na organização e melhoria da escrita. Todo o conteúdo foi revisado pelos integrantes do grupo, que são responsáveis pela veracidade das informações. A IA foi utilizada apenas como apoio, não substituindo o trabalho do grupo, mantendo a integridade acadêmica.

