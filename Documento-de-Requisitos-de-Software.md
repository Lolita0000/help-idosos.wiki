<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Elo de Cuidado — Documento de Requisitos de Software</h1>
<blockquote>
<p><strong>Grupo:</strong> 10 | <strong>Data:</strong> 18/Abril/2026 | <strong>Instituição:</strong> UCB, 2026</p>
</blockquote>
<hr>
<h2>Sumário</h2>
<ol>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#1-introdu%C3%A7%C3%A3o">Introdução</a>
<ul>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#11-prop%C3%B3sito-do-documento">1.1 Propósito do documento</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#12-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es">1.2 Definições, acrônimos e abreviações</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#13-metodologia-de-elicita%C3%A7%C3%A3o">1.3 Metodologia de elicitação</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#14-refer%C3%AAncia-ao-documento-de-vis%C3%A3o">1.4 Referência ao Documento de Visão</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#2-vis%C3%A3o-geral-dos-requisitos-funcionais">Visão Geral dos Requisitos Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#3-especifica%C3%A7%C3%A3o-dos-requisitos-funcionais">Especificação dos Requisitos Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#4-lista-de-regras-de-neg%C3%B3cio">Lista de Regras de Negócio</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#5-lista-de-requisitos-n%C3%A3o-funcionais">Lista de Requisitos Não Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#6-declara%C3%A7%C3%A3o-de-uso-%C3%A9tico-e-respons%C3%A1vel-de-intelig%C3%AAncia-artificial">Declaração de Uso Ético e Responsável de IA</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#7-diagrama-de-mer">Diagrama de MER</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#8-diagrama-de-classe">Diagrama de Classe</a></li>
</ol>
<hr>
<h2>1. Introdução</h2>
<h3>1.1 Propósito do documento</h3>
<p>O documento tem como objetivo apresentar e organizar os requisitos do sistema <strong>Elo de Cuidado</strong>, servindo como base para o desenvolvimento, testes e evolução da aplicação. A ideia é garantir que todas as funcionalidades e regras de negócio estejam bem definidas, facilitando o entendimento entre todos os envolvidos no projeto.</p>
<hr>
<h3>1.2 Definições, acrônimos e abreviações</h3>

Termo | Definição
-- | --
Workspace | Espaço onde acontece o acompanhamento de uma pessoa, reunindo os membros envolvidos no cuidado.
Sujeito | Pessoa que está sendo acompanhada no workspace.
Membro | Usuário que participa de um workspace.
Administrador | Membro responsável por gerenciar o workspace, como adicionar pessoas e gerar convites.
Entry (Registro) | Anotação feita no diário de saúde.
CRUD | Conjunto de operações básicas do sistema: criar, visualizar, editar e excluir.
LGPD | Lei Geral de Proteção de Dados, responsável por regulamentar o uso de dados pessoais.
AuditLog | Registro das ações importantes realizadas dentro do sistema.
JWT | Padrão de autenticação utilizado para controle de acesso entre cliente e servidor.
SPA | Single Page Application — modelo de aplicação web em que a página é carregada uma vez e atualizada dinamicamente.
ORM | Técnica de mapeamento objeto-relacional usada para comunicação com o banco de dados. No projeto, utiliza-se o Entity Framework.


<hr>
<p><em>Documento elaborado pelo Grupo 10 — UCB, 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Elo de Cuidado — Documento de Requisitos de Software

> **Grupo:** 10 | **Data:** 18/Abril/2026 | **Instituição:** UCB, 2026

---

## Sumário

1. [[Introdução](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#1-introdu%C3%A7%C3%A3o)](#1-introdução)
   - [[1.1 Propósito do documento](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#11-prop%C3%B3sito-do-documento)](#11-propósito-do-documento)
   - [[1.2 Definições, acrônimos e abreviações](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#12-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)](#12-definições-acrônimos-e-abreviações)
   - [[1.3 Metodologia de elicitação](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#13-metodologia-de-elicita%C3%A7%C3%A3o)](#13-metodologia-de-elicitação)
   - [[1.4 Referência ao Documento de Visão](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#14-refer%C3%AAncia-ao-documento-de-vis%C3%A3o)](#14-referência-ao-documento-de-visão)
2. [[Visão Geral dos Requisitos Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#2-vis%C3%A3o-geral-dos-requisitos-funcionais)](#2-visão-geral-dos-requisitos-funcionais)
3. [[Especificação dos Requisitos Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#3-especifica%C3%A7%C3%A3o-dos-requisitos-funcionais)](#3-especificação-dos-requisitos-funcionais)
4. [[Lista de Regras de Negócio](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#4-lista-de-regras-de-neg%C3%B3cio)](#4-lista-de-regras-de-negócio)
5. [[Lista de Requisitos Não Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#5-lista-de-requisitos-n%C3%A3o-funcionais)](#5-lista-de-requisitos-não-funcionais)
6. [[Declaração de Uso Ético e Responsável de IA](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#6-declara%C3%A7%C3%A3o-de-uso-%C3%A9tico-e-respons%C3%A1vel-de-intelig%C3%AAncia-artificial)](#6-declaração-de-uso-ético-e-responsável-de-inteligência-artificial)
7. [[Diagrama de MER](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#7-diagrama-de-mer)](#7-diagrama-de-mer)
8. [[Diagrama de Classe](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#8-diagrama-de-classe)](#8-diagrama-de-classe)

---

## 1. Introdução

### 1.1 Propósito do documento

O documento tem como objetivo apresentar e organizar os requisitos do sistema **Elo de Cuidado**, servindo como base para o desenvolvimento, testes e evolução da aplicação. A ideia é garantir que todas as funcionalidades e regras de negócio estejam bem definidas, facilitando o entendimento entre todos os envolvidos no projeto.

---

### 1.2 Definições, acrônimos e abreviações

| Termo | Definição |
|---|---|
| **Workspace** | Espaço onde acontece o acompanhamento de uma pessoa, reunindo os membros envolvidos no cuidado. |
| **Sujeito** | Pessoa que está sendo acompanhada no workspace. |
| **Membro** | Usuário que participa de um workspace. |
| **Administrador** | Membro responsável por gerenciar o workspace, como adicionar pessoas e gerar convites. |
| **Entry (Registro)** | Anotação feita no diário de saúde. |
| **CRUD** | Conjunto de operações básicas do sistema: criar, visualizar, editar e excluir. |
| **LGPD** | Lei Geral de Proteção de Dados, responsável por regulamentar o uso de dados pessoais. |
| **AuditLog** | Registro das ações importantes realizadas dentro do sistema. |
| **JWT** | Padrão de autenticação utilizado para controle de acesso entre cliente e servidor. |
| **SPA** | Single Page Application — modelo de aplicação web em que a página é carregada uma vez e atualizada dinamicamente. |
| **ORM** | Técnica de mapeamento objeto-relacional usada para comunicação com o banco de dados. No projeto, utiliza-se o Entity Framework. |

---

### 1.3 Metodologia de elicitação

Os requisitos do sistema foram definidos a partir da análise do problema, considerando situações reais de acompanhamento de saúde. Para isso, foram utilizadas as seguintes abordagens:

- Levantamento de necessidades com base no contexto do problema;
- Criação de histórias de usuário para representar as funcionalidades;
- Revisões no processo para ajustar e melhorar os requisitos.

Essas atividades foram realizadas durante a fase inicial do projeto, ajudando a construir uma base para o desenvolvimento.

---

### 1.4 Referência ao Documento de Visão

Este documento está relacionado ao **Documento de Visão** do sistema Elo de Cuidado, onde estão descritos o objetivo da aplicação, o público-alvo e as principais ideias do projeto. Ele serve como referência para garantir que os requisitos aqui estejam alinhados com o propósito do sistema.

---

## 2. Visão Geral dos Requisitos Funcionais

Para este projeto, foi escolhida a abordagem de **Histórias de Usuário**, pois ela facilita descrever o sistema a partir do ponto de vista de quem realmente vai utilizá-lo.

De forma geral, o sistema foi pensado para apoiar o acompanhamento de saúde de maneira colaborativa. As principais funcionalidades envolvem:

- Criação e gerenciamento de workspaces;
- Cadastro e autenticação de usuários;
- Entrada de novos membros por meio de código de convite;
- Registro, edição e exclusão de observações no diário;
- Visualização do histórico de registros;
- Geração de relatórios em PDF;
- Controle de acesso conforme o tipo de usuário;
- Registro de ações importantes para fins de auditoria.

As funcionalidades mais importantes, como login, criação de workspace e registro de entradas, foram priorizadas, pois são essenciais para o funcionamento básico do sistema.

### Tabela de Histórias de Usuário

| ID | Título | Valor de Negócio | Prioridade (MoSCoW) | Estimativa | Dependências |
|---|---|---|---|---|---|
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

## 3. Especificação dos Requisitos Funcionais

---

### HU-01 — Criar workspace

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** um usuário autenticado no sistema,
> **POSSO** criar um workspace de cuidado preenchendo as informações sobre o espaço e o sujeito acompanhado,
> **PARA** iniciar o acompanhamento de saúde de uma pessoa de forma centralizada, organizada e acessível a todos os membros envolvidos no cuidado.

<details>
<summary>📋 Cenário 1: Criação com sucesso</summary>

**DADO** que estou autenticado no sistema e visualizo o painel "Meus Workspaces"
E clico no botão "+ Novo Workspace" no canto superior direito
E o modal de criação é exibido com o formulário em branco
E preencho o campo "Nome do Workspace" com "Cuidados do Sr. João"
E preencho "Nome Completo do Sujeito" com "João Carlos Pereira" e a idade

**QUANDO** clico no botão "Criar Workspace"

**ENTÃO** o sistema cria o workspace com os dados informados
E me define automaticamente como administrador do workspace recém-criado
E fecha o modal e redireciona para a tela interna do workspace, exibindo o painel de registros vazio com a mensagem _"Nenhuma entrada ainda. Clique em + Nova Entrada para começar."_
E exibe uma notificação de sucesso verde no topo da tela: _"Workspace criado com sucesso!"_

</details>

<details>
<summary>📋 Cenário 2: Definição do sujeito acompanhado</summary>

**DADO** que estou no formulário de criação de workspace

**QUANDO** preencho o nome do sujeito e clico do botão em "Criar Workspace"

**ENTÃO** o sistema registra o sujeito como um participante especial do workspace, identificando-o internamente como a pessoa cujo estado de saúde será acompanhado, diferenciando-o dos demais membros
E o nome do sujeito aparece destacado no topo do painel interno do workspace com o ícone de pessoa acompanhada (ícone de coração) ao lado
E o sujeito **NÃO** recebe convite automático — ele só acessa se o administrador gerar um código de convite separadamente (conforme HU-03)

</details>

<details>
<summary>📋 Cenário 3: Dados incompletos</summary>

**DADO** que estou autenticado e abri o modal de criação de workspace
E preencho apenas o "Nome do Workspace" e deixo "Nome do Sujeito" em branco

**QUANDO** clico no botão "Criar Workspace"

**ENTÃO** o sistema impede a criação e mantém o modal aberto
E destaca os campos pendentes com borda vermelha (`#D32F2F`) e exibe abaixo de cada campo a mensagem: _"Este campo é obrigatório."_
E o foco do cursor é movido automaticamente para o primeiro campo pendente

</details>

<details>
<summary>📋 Cenário 4: Nome do Workspace já existente para o mesmo usuário</summary>

**DADO** que já possuo um workspace chamado "Cuidados do Sr. João"
E abro o modal de criação e preencho novamente o nome "Cuidados do Sr. João" com dados diferentes

**QUANDO** clico em "Criar Workspace"

**ENTÃO** o sistema permite a criação, pois workspaces com nomes iguais são permitidos desde que pertençam ao mesmo administrador
E os dois workspaces aparecem listados separadamente na tela inicial, identificados pela data de criação

</details>

<details>
<summary>📋 Cenário 5: Cancelamento da criação</summary>

**DADO** que estou com o modal de criação aberto e parcialmente preenchido

**QUANDO** clico no botão "Cancelar" ou no ícone "X" no canto superior direito do modal

**ENTÃO** o sistema fecha o modal sem salvar nenhum dado
E nenhum workspace é criado
E o painel "Meus Workspaces" permanece inalterado

</details>

> **Regras de Negócio Vinculadas:** RN-001, RN-002, RN-013

---

### HU-02 — Cadastrar e autenticar usuário

**Responsável:** Ludmila Alves

**Descrição:**

> **SENDO** uma pessoa que deseja utilizar o sistema Elo de Cuidado,
> **POSSO** me cadastrar informando meus dados pessoais e criar uma senha, e em seguida realizar login com e-mail e senha,
> **PARA** acessar o sistema de forma segura e gerenciar os workspaces dos quais faço parte.

<details>
<summary>📋 Cenário 1: Cadastro com sucesso</summary>

**DADO** que estou na tela de boas-vindas e clico em "Criar Conta"
E preencho "Nome Completo" com "Ana Paula Ferreira"
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "Senha@2026" (a barra de força exibe "Forte" em verde)
E preencho "Confirmar Senha" com "Senha@2026"

**QUANDO** clico no botão "Cadastrar"

**ENTÃO** o sistema valida os dados, cria minha conta e gera um token JWT de autenticação
E redireciona para a tela inicial exibindo a mensagem: _"Bem-vinda(o), Ana Paula! Crie seu primeiro workspace para começar."_

</details>

<details>
<summary>📋 Cenário 2: Login com sucesso</summary>

**DADO** que estou na tela de boas-vindas e clico em "Já tenho uma conta — Entrar"
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "Senha@2026"

**QUANDO** clico no botão "Entrar"

**ENTÃO** o sistema autentica meu acesso via token JWT e armazena o token na sessão do navegador
E redireciona para a tela inicial exibindo a lista de workspaces dos quais faço parte

</details>

<details>
<summary>📋 Cenário 3: Senha incorreta</summary>

**DADO** que estou na tela de login e preencho a senha errada

**QUANDO** clico em "Entrar"

**ENTÃO** o sistema exibe a mensagem de erro em vermelho: _"E-mail ou senha incorretos. Verifique seus dados e tente novamente."_
E o campo Senha é esvaziado automaticamente
E após **5 tentativas consecutivas com falha**, a conta é bloqueada por 15 minutos com a mensagem: _"Muitas tentativas incorretas. Tente novamente em 15 minutos."_

</details>

<details>
<summary>📋 Cenário 4: Campos obrigatórios em branco</summary>

**DADO** que deixo um ou mais campos obrigatórios sem preencher

**QUANDO** clico no botão "Cadastrar" ou "Entrar"

**ENTÃO** o sistema bloqueia o envio do formulário sem fazer requisição ao servidor
E destaca os campos vazios com borda vermelha e exibe: _"Este campo é obrigatório."_

</details>

<details>
<summary>📋 Cenário 5: Senhas não coincidem no cadastro</summary>

**ENTÃO** o sistema exibe: _"As senhas não coincidem. Por favor, verifique."_
E ambos os campos de senha são destacados com borda vermelha
E a conta não é criada

</details>

<details>
<summary>📋 Cenário 6: E-mail já cadastrado</summary>

**ENTÃO** o sistema exibe: _"Este e-mail já está em uso. Faça login ou recupere sua senha."_
E nenhuma nova conta é criada

</details>

<details>
<summary>📋 Cenário 7: Formato de e-mail inválido</summary>

**ENTÃO** o sistema exibe: _"Informe um endereço de e-mail válido."_
E o campo é destacado com borda vermelha

</details>

> **Regras de Negócio Vinculadas:** RN-013, RN-009

---

### HU-03 — Entrar por convite

**Responsável:** Anna Júlia

**Descrição:**

> **SENDO** usuário autenticado no sistema,
> **POSSO** inserir um código de convite gerado pelo administrador para ingressar em um workspace existente,
> **PARA** participar do acompanhamento colaborativo de saúde do sujeito, com acesso aos registros e ao histórico do workspace.

<details>
<summary>📋 Cenário 1: Ingresso com código válido</summary>

**DADO** que recebi o código "ELC-38XZ" do administrador

**QUANDO** preencho o campo "Código de Convite" e clico em "Confirmar"

**ENTÃO** o sistema valida o código (dentro do prazo de 24h) e me adiciona como membro
E exibe a notificação: _"Você foi adicionado ao workspace Cuidados da Vovó Rosa!"_
E o workspace aparece imediatamente na minha lista e sou redirecionado para ele

</details>

<details>
<summary>📋 Cenário 2: Código expirado (prazo de 24h vencido)</summary>

**ENTÃO** o sistema exibe em laranja: _"Este código de convite expirou. Solicite um novo código ao administrador do workspace."_

</details>

<details>
<summary>📋 Cenário 3: Código inexistente ou com erro de digitação</summary>

**ENTÃO** o sistema exibe em vermelho: _"Código inválido. Verifique se o código foi digitado corretamente e tente novamente."_

</details>

<details>
<summary>📋 Cenário 4: Usuário já é membro do workspace</summary>

**ENTÃO** o sistema exibe em azul: _"Você já é membro deste workspace."_
E meu vínculo com o workspace não é duplicado

</details>

<details>
<summary>📋 Cenário 5: Campo de código em branco</summary>

**ENTÃO** o sistema bloqueia a submissão e exibe: _"Este campo é obrigatório."_

</details>

> **Regras de Negócio Vinculadas:** RN-004, RN-005, RN-001, RN-003

---

### HU-04 — Registrar entrada no diário

**Responsável:** Ana Júlia

**Descrição:**

> **SENDO** membro de um workspace,
> **POSSO** registrar uma observação de saúde no diário do workspace, preenchendo categoria, descrição e data do ocorrido,
> **PARA** manter o histórico de saúde do sujeito acompanhado sempre atualizado, preciso e acessível.

<details>
<summary>📋 Cenário 1: Registro com sucesso</summary>

**QUANDO** preencho Categoria, Título e Descrição e clico em "Salvar Entrada"

**ENTÃO** o sistema salva o registro vinculando-o ao meu usuário como autor e registra o timestamp exato de criação
E fecha o modal e exibe: _"Entrada registrada com sucesso!"_
E o novo card aparece no topo do painel do histórico com: tag de categoria, título, autor, data/hora e os primeiros 100 caracteres da descrição com "... ver mais"

</details>

<details>
<summary>📋 Cenário 2: Campos obrigatórios não preenchidos</summary>

**ENTÃO** o sistema impede o salvamento e destaca os campos Título e Descrição com borda vermelha e exibe: _"Este campo é obrigatório."_

</details>

<details>
<summary>📋 Cenário 3: Associação automática ao autor e timestamp</summary>

**ENTÃO** o sistema registra automaticamente o usuário como autor da entrada e o timestamp do servidor
E essas informações **não podem ser editadas manualmente** por nenhum membro, garantindo a integridade e rastreabilidade do histórico

</details>

<details>
<summary>📋 Cenário 4: Seleção de categoria</summary>

**ENTÃO** o sistema persiste a entrada com a categoria selecionada
E o card no histórico exibe uma tag colorida com o nome da categoria
E o filtro de categoria em HU-08 passa a listar esta entrada ao selecionar a categoria correspondente

</details>

> **Regras de Negócio Vinculadas:** RN-013

---

### HU-05 — Solicitar exclusão de dados (LGPD)

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** usuário cadastrado no sistema,
> **POSSO** solicitar a exclusão completa e irreversível de todos os meus dados pessoais,
> **PARA** exercer meu direito à privacidade e ao esquecimento conforme a **LGPD (Lei nº 13.709/2018)**.

<details>
<summary>📋 Cenário 1: Exclusão solicitada e confirmada com sucesso</summary>

**DADO** que acesso "Minha Conta" > "Privacidade e Dados" e confirmo nas duas etapas do modal

**ENTÃO** o sistema remove todos os meus dados pessoais (nome, e-mail, senha), registros de autoria e vínculos de workspace de forma **irreversível**
E encerra minha sessão imediatamente e invalida o token JWT
E redireciona para a tela de boas-vindas com a mensagem: _"Sua conta e todos os dados associados foram removidos com sucesso. Obrigado por usar o Elo de Cuidado."_

</details>

<details>
<summary>📋 Cenário 2: Cancelamento da solicitação</summary>

**QUANDO** clico em "Cancelar" ou no ícone "X" do modal

**ENTÃO** o sistema fecha o modal sem realizar nenhuma alteração

</details>

<details>
<summary>📋 Cenário 3: Usuário é administrador de workspace ativo</summary>

**ENTÃO** o sistema interrompe o fluxo e exibe em laranja: _"Você é administrador de um ou mais workspaces com membros ativos. Transfira a administração para outro membro antes de prosseguir com a exclusão da conta."_
E a exclusão da conta permanece **bloqueada** até que a transferência seja concluída

</details>

> **Regras de Negócio Vinculadas:** RN-011, RN-012, RN-001

---

### HU-06 — Editar registro

**Responsável:** Dérick Rangel

**Descrição:**

> **SENDO** autor de um registro no diário,
> **POSSO** editar o conteúdo da minha entrada alterando os campos de categoria, título e descrição,
> **PARA** corrigir informações registradas de forma incorreta sem precisar excluir e recriar o registro.

<details>
<summary>📋 Cenário 1: Edição com sucesso</summary>

**QUANDO** clico no ícone de lápis no card, altero o conteúdo e clico em "Salvar Alterações"

**ENTÃO** o sistema substitui o conteúdo anterior pelo novo
E o card passa a exibir a tag cinza _"Editado em [data/hora]"_ abaixo do nome do autor
E a ação é registrada automaticamente no AuditLog com: nome do responsável, tipo de ação, identificação do registro e momento exato da alteração
E exibe a notificação azul: _"Registro atualizado com sucesso!"_

</details>

<details>
<summary>📋 Cenário 2: Tentativa de edição por outro membro</summary>

**ENTÃO** o ícone de lápis **não é exibido** para membros que não são autores do registro
E caso haja tentativa de acesso forçado via requisição, o sistema retorna erro **403**: _"Você não tem permissão para editar este registro."_

</details>

<details>
<summary>📋 Cenário 3: Campos obrigatórios vazios após edição</summary>

**ENTÃO** o sistema impede o salvamento e destaca o campo com borda vermelha: _"Este campo não pode ficar vazio."_

</details>

<details>
<summary>📋 Cenário 4: Cancelamento da edição</summary>

**ENTÃO** o sistema exibe o alerta: _"Deseja descartar as alterações? As modificações não salvas serão perdidas."_
E se confirmar "Descartar", o modal é fechado e o registro permanece com o conteúdo original

</details>

> **Regras de Negócio Vinculadas:** RN-008, RN-010

---

### HU-07 — Excluir registro

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** autor de uma entrada ou administrador do workspace,
> **POSSO** excluir um registro do diário mediante confirmação,
> **PARA** manter a confiabilidade e a relevância do histórico de saúde do sujeito.

<details>
<summary>📋 Cenário 1: Exclusão pelo autor com sucesso</summary>

**QUANDO** clico no ícone de lixeira e confirmo no modal

**ENTÃO** o sistema marca o registro como excluído, registrando o timestamp exato do servidor
E o card desaparece imediatamente do painel do histórico para todos os membros
E exibe: _"Registro excluído com sucesso."_

</details>

<details>
<summary>📋 Cenário 2: Exclusão pelo administrador</summary>

**ENTÃO** o sistema registra automaticamente no AuditLog: nome do responsável, identificação do registro, nome do autor original e momento exato da exclusão
E exibe: _"Registro excluído pelo administrador."_

</details>

<details>
<summary>📋 Cenário 3: Tentativa por membro sem permissão</summary>

**ENTÃO** o ícone de lixeira **não é exibido** para membros sem permissão
E caso haja tentativa de acesso forçado, o sistema retorna acesso negado: _"Você não tem permissão para excluir este registro."_

</details>

<details>
<summary>📋 Cenário 4: Cancelamento da exclusão</summary>

**ENTÃO** o sistema fecha o modal sem realizar nenhuma alteração e o registro permanece visível

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-007, RN-010

---

### HU-08 — Visualizar histórico

**Responsável:** Letícia Rodrigues

**Descrição:**

> **SENDO** membro de um workspace,
> **POSSO** visualizar o histórico completo de todas as entradas do diário, aplicando filtros por categoria e autor,
> **PARA** acompanhar a evolução do estado de saúde do sujeito ao longo do tempo.

<details>
<summary>📋 Cenário 1: Histórico com registros</summary>

**ENTÃO** o sistema carrega e exibe os cards em ordem do mais recente para o mais antigo
E o contador exibe "Exibindo X de Y registros"
E registros com status `deleted` **NÃO** aparecem na listagem

</details>

<details>
<summary>📋 Cenário 2: Histórico vazio</summary>

**ENTÃO** o sistema exibe a mensagem: _"Nenhuma entrada registrada ainda. Clique em + Nova Entrada para começar o acompanhamento."_
E o botão "+ Nova Entrada" é exibido em destaque verde

</details>

<details>
<summary>📋 Cenário 3: Filtro por categoria aplicado</summary>

**ENTÃO** o sistema recarrega a lista exibindo apenas os registros com a categoria selecionada
E o contador é atualizado corretamente

</details>

<details>
<summary>📋 Cenário 4: Filtro por autor aplicado</summary>

**ENTÃO** o sistema exibe apenas os registros criados pelo autor selecionado
E o contador é atualizado corretamente

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-013

---

### HU-09 — Gerar Relatório em PDF

**Responsável:** Maria Sabrina Pinho

**Descrição:**

> **SENDO** membro do workspace,
> **POSSO** gerar um relatório em PDF do histórico de registros, definindo período e categorias a incluir,
> **PARA** compartilhar informações de saúde do sujeito com médicos, fisioterapeutas ou familiares que não têm acesso ao sistema.

<details>
<summary>📋 Cenário 1: Geração com sucesso</summary>

**QUANDO** defino o período, categorias e clico em "Gerar e Baixar PDF"

**ENTÃO** o sistema exibe a animação de carregamento: _"Gerando relatório..."_
E em no máximo **10 segundos**, o download é iniciado automaticamente com nome no formato:
`EloDeCuidado_[NomeWorkspace]_[DataInicio]_[DataFim].pdf`

O PDF contém:
- Capa com nome do workspace, nome do sujeito e período
- Lista de registros com tag de categoria, título, autor, data/hora e descrição completa
- Rodapé com data de geração do relatório

</details>

<details>
<summary>📋 Cenário 2: Nenhum registro encontrado</summary>

**ENTÃO** o sistema exibe: _"Nenhum registro encontrado para os filtros selecionados. Ajuste o período ou as categorias e tente novamente."_
E nenhum arquivo PDF é gerado
E o painel de configuração permanece aberto para ajuste

</details>

<details>
<summary>📋 Cenário 3: Campos de período obrigatórios em branco</summary>

**ENTÃO** o sistema destaca o campo com borda vermelha e exibe: _"Informe a data de início do período."_
E nenhuma geração de PDF é iniciada

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-013

---

### HU-10 — Redefinir senha de membro

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** um administrador de workspace,
> **POSSO** redefinir a senha de qualquer membro do meu workspace,
> **PARA** recuperar o acesso ao sistema sem depender de suporte técnico externo.

<details>
<summary>📋 Cenário 1: Redefinição pelo administrador com sucesso</summary>

**QUANDO** clico em "Enviar Link" nas configurações do membro

**ENTÃO** o sistema envia um e-mail de redefinição ao membro com link temporário válido por **1 hora**
E exibe a notificação azul: _"Link de redefinição enviado para [email]."_

</details>

<details>
<summary>📋 Cenário 2: Acesso ao link de redefinição válido</summary>

**QUANDO** o membro clica no link dentro do prazo de 1 hora e define a nova senha

**ENTÃO** o sistema atualiza a senha, invalida o link e invalida todas as sessões ativas anteriores
E redireciona para a tela de login com: _"Senha atualizada com sucesso! Faça login com sua nova senha."_

</details>

<details>
<summary>📋 Cenário 3: Link de redefinição expirado</summary>

**ENTÃO** o sistema exibe: _"Este link expirou ou já foi utilizado. Por segurança, cada link de redefinição é válido por 1 hora e para um único uso."_
E exibe o botão "Solicitar Novo Link"

</details>

> **Regras de Negócio Vinculadas:** RN-009

---

### HU-11 — Registrar observações como sujeito

**Responsável:** Letícia Rodrigues

**Descrição:**

> **SENDO** sujeito acompanhado em um workspace,
> **POSSO** registrar minhas próprias observações sobre meu estado de saúde usando o mesmo formulário disponível aos demais membros,
> **PARA** contribuir ativamente com o histórico colaborativo a partir da minha perspectiva pessoal.

<details>
<summary>📋 Cenário 1: Registro com sucesso pelo sujeito</summary>

**QUANDO** o sujeito preenche e salva uma entrada

**ENTÃO** o sistema salva a entrada associada ao perfil do sujeito
E o card no histórico é exibido com **borda dourada** e a identificação **"Perspectiva do Sujeito"**, diferenciando visualmente para todos os membros
E todos os membros do workspace visualizam a entrada no histórico

</details>

<details>
<summary>📋 Cenário 2: Campos obrigatórios não preenchidos</summary>

**ENTÃO** a validação é idêntica à aplicada para os demais membros (HU-04, Cenário 2)

</details>

<details>
<summary>📋 Cenário 3: Edição e exclusão das próprias entradas pelo sujeito</summary>

**ENTÃO** o ícone de lápis e o ícone de lixeira são exibidos no card, pois o sujeito é o autor
E pode editar e excluir suas próprias entradas seguindo os mesmos fluxos de HU-06 e HU-07

</details>

> **Regras de Negócio Vinculadas:** RN-002, RN-013

---

### HU-12 — Criar workspace pessoal

**Responsável:** Ludmila Alves

**Descrição:**

> **SENDO** usuário que deseja acompanhar sua própria saúde,
> **POSSO** criar um workspace onde sou simultaneamente administrador e sujeito acompanhado,
> **PARA** registrar e organizar informações sobre meu próprio estado de saúde ao longo do tempo.

<details>
<summary>📋 Cenário 1: Criação do workspace pessoal com sucesso</summary>

**DADO** que seleciono "Para mim mesmo (Workspace Pessoal)" e o campo "Nome do Sujeito" é preenchido automaticamente com meu nome (bloqueado para edição)

**QUANDO** preencho o nome do workspace e clico em "Criar Workspace"

**ENTÃO** o sistema me define como administrador e também como sujeito acompanhado
E redireciona para a tela interna com: _"Workspace pessoal criado! Você é o administrador e o sujeito acompanhado deste espaço."_

</details>

<details>
<summary>📋 Cenário 2: Compartilhamento com outro usuário</summary>

**ENTÃO** o convidado ingressa como membro com papel padrão
E o workspace passa a funcionar de forma colaborativa sem alterar meu papel de sujeito acompanhado

</details>

<details>
<summary>📋 Cenário 3: Nome do workspace em branco</summary>

**ENTÃO** o sistema bloqueia a criação e exibe: _"Este campo é obrigatório."_
E o campo de sujeito permanece bloqueado e preenchido automaticamente

</details>

<details>
<summary>📋 Cenário 4: Visualização do workspace pessoal na lista inicial</summary>

**ENTÃO** o workspace aparece na lista com ícone especial de pessoa (indicando que sou o sujeito)
E um badge **"Workspace Pessoal"** é exibido abaixo do nome para distingui-lo dos demais

</details>

> **Regras de Negócio Vinculadas:** RN-001, RN-002, RN-003

---

## 4. Lista de Regras de Negócio

| ID | Nome | Descrição | Impacto |
|---|---|---|---|
| **RN-001** | Administrador do Workspace | Ao criar um workspace, o usuário criador assume automaticamente o papel de administrador. Cada workspace possui exatamente um administrador responsável. | HU-01, HU-03 |
| **RN-002** | Sujeito Acompanhado | Cada workspace deve possuir exatamente um sujeito acompanhado, representado por um membro com a flag `is_subject` ativa. | HU-01 |
| **RN-003** | Participação em Múltiplos Workspaces | Um usuário pode participar de vários workspaces com a mesma conta, assumindo papéis diferentes em cada um. | HU-03, HU-12 |
| **RN-004** | Acesso por Convite | O acesso a um workspace ocorre exclusivamente por convite, por meio de código gerado pelo administrador com prazo de expiração de 24 horas. | HU-03 |
| **RN-005** | Validade do Código de Convite | Códigos de convite expirados não podem ser utilizados. Um novo código deve ser gerado pelo administrador para substituí-lo. | HU-03 |
| **RN-006** | Exclusão Lógica de Registros | Registros excluídos não são removidos fisicamente do banco de dados; recebem status `deleted` e timestamp de exclusão. O conteúdo original é preservado para fins de auditoria. | HU-07, HU-08 |
| **RN-007** | Permissão de Exclusão de Registros | Apenas o autor do registro ou o administrador do workspace podem excluir entradas do diário. Outros membros não possuem essa permissão. | HU-07 |
| **RN-008** | Edição de Registros | A edição substitui o conteúdo anterior sem histórico de versões, registrando o status `edited` e o timestamp da alteração. Apenas o autor pode editar seu próprio registro. | HU-06 |
| **RN-009** | Recuperação de Senha | Apenas administradores possuem recuperação de senha por iniciativa própria. Usuários comuns têm suas senhas redefinidas pelo administrador do workspace. | HU-10 |
| **RN-010** | Registro de Auditoria | Toda ação sensível (edição e exclusão de registros e remoção de membros) deve ser registrada na tabela AuditLog com identificação do usuário responsável, entidade afetada e timestamp da ação. | HU-06, HU-07 |
| **RN-011** | Direito ao Esquecimento (LGPD) | O sistema deve permitir a exclusão completa e irreversível dos dados de um usuário mediante solicitação. A operação não pode ser desfeita. | HU-05 |
| **RN-012** | Exclusão de Workspace | Ao deletar um workspace ou quando o administrador sai sem transferir a administração, todos os dados associados são removidos permanentemente. | HU-01, HU-05 |
| **RN-013** | Autenticação Obrigatória | O acesso ao sistema e aos dados dos workspaces só pode ser realizado por usuários autenticados. Requisições sem token válido são rejeitadas. | HU-02 |

---

## 5. Lista de Requisitos Não Funcionais

### RNF-001 — Desempenho: Tempo de Resposta

- **Descrição:** O sistema deve responder às principais operações (login, criação de registro e visualização do histórico) em até 150 ms em condições normais de uso (até 100 usuários simultâneos).
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Testes via aba Network do navegador e chamadas via API (Swagger).
- **Critério de aceitação:** Pelo menos 90% das requisições devem ter tempo de resposta igual ou inferior a 150 ms.

### RNF-002 — Segurança: Controle de Acesso

- **Descrição:** O sistema deve garantir que usuários só acessem dados dos workspaces dos quais fazem parte, impedindo acessos não autorizados.
- **Classificação:** Segurança
- **Método de verificação:** Testes manuais de tentativa de acesso indevido e revisão de código dos endpoints.
- **Critério de aceitação:** Nenhum usuário consegue acessar dados de outro workspace sem permissão.

### RNF-003 — Segurança: Autenticação Obrigatória

- **Descrição:** O sistema deve exigir autenticação para acesso a qualquer funcionalidade ou dado sensível.
- **Classificação:** Segurança
- **Método de verificação:** Testes manuais tentando acessar rotas sem autenticação.
- **Critério de aceitação:** Todas as rotas protegidas retornam erro ao serem acessadas sem login.

### RNF-004 — Usabilidade: Facilidade de Uso

- **Descrição:** O sistema deve oferecer interface acessível para idosos, com botões de tamanho adequado, bom contraste de cores e navegação simplificada.
- **Classificação:** Usabilidade
- **Método de verificação:** Testes manuais com foco em acessibilidade visual e de navegação.
- **Critério de aceitação:** Todos os elementos interativos principais são acionáveis sem dificuldade e o contraste atende ao mínimo recomendado (WCAG AA).

### RNF-005 — Confiabilidade: Persistência de Dados

- **Descrição:** O sistema não deve perder registros confirmados, mesmo após reinicialização dos containers. O sistema deve realizar backups automáticos periódicos para garantir a recuperação dos dados em caso de falha.
- **Classificação:** Confiabilidade
- **Método de verificação:** Testes em ambiente Docker com reinicialização do sistema.
- **Critério de aceitação:** Todos os dados previamente salvos permanecem disponíveis após reinício. Backups são gerados automaticamente e permitem restauração dos dados.

### RNF-006 — Segurança: Auditoria de Ações

- **Descrição:** Toda ação sensível (edição, exclusão de registros e remoção de membros) deve ser registrada com usuário, ação e data/hora.
- **Classificação:** Segurança
- **Método de verificação:** Verificação direta na tabela de auditoria após execução das ações.
- **Critério de aceitação:** 100% das ações sensíveis realizadas possuem registro correspondente.

### RNF-007 — Manutenibilidade: Organização do Código

- **Descrição:** O sistema deve manter separação clara entre camadas (controller, service e repository), facilitando manutenção e evolução.
- **Classificação:** Manutenibilidade
- **Método de verificação:** Revisão de código durante pull requests.
- **Critério de aceitação:** Todas as funcionalidades seguem a separação de camadas definida.

### RNF-008 — Eficiência: Uso de Recursos

- **Descrição:** O sistema não deve apresentar vazamentos de memória durante uso contínuo de até 30 minutos.
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Monitoramento de uso de memória durante execução contínua.
- **Critério de aceitação:** Uso de memória permanece estável sem crescimento anormal.

### RNF-009 — Portabilidade: Ambiente Conteinerizado

- **Descrição:** O sistema deve ser executável em diferentes ambientes utilizando Docker.
- **Classificação:** Portabilidade
- **Método de verificação:** Execução do sistema em diferentes máquinas utilizando containers.
- **Critério de aceitação:** O sistema inicia e funciona corretamente em qualquer ambiente com Docker instalado.

### RNF-010 — Compatibilidade: Navegadores

- **Descrição:** O sistema deve funcionar corretamente nos principais navegadores modernos (Chrome, Edge e Firefox).
- **Classificação:** Compatibilidade
- **Método de verificação:** Testes manuais em diferentes navegadores.
- **Critério de aceitação:** Todas as funcionalidades principais operam sem erros nos navegadores testados.

### RNF-011 — Disponibilidade

- **Descrição:** O sistema deve estar disponível pelo menos **99,98%** do tempo.
- **Classificação:** Confiabilidade
- **Método de verificação:** Monitoramento de uptime em ambiente de produção.
- **Critério de aceitação:** Tempo de indisponibilidade não ultrapassa aproximadamente 1h45min por ano.

### RNF-012 — Escalabilidade

- **Descrição:** O sistema deve suportar entre 100 e 1.000 usuários simultâneos sem perda de desempenho.
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Testes de carga simulando 1.000 acessos simultâneos.
- **Critério de aceitação:** O sistema mantém tempo de resposta dentro do limite definido no RNF-001 com até 1.000 usuários simultâneos.

---

## 6. Declaração de Uso Ético e Responsável de Inteligência Artificial

Durante a elaboração deste documento, foram utilizadas as ferramentas **ChatGPT (OpenAI)** e **Claude (Anthropic)** como apoio na organização e melhoria da escrita. Todo o conteúdo foi revisado pelos integrantes do grupo, que são responsáveis pela veracidade das informações.

A IA foi utilizada apenas como apoio, não substituindo o trabalho do grupo, mantendo a integridade acadêmica.

---

## 7. Diagrama de MER

> ℹ️ _Consulte o documento original (PDF) para visualizar o Diagrama de MER completo._

**Entidades identificadas no diagrama:**

| Entidade | Campos principais |
|---|---|
| **User** | id (PK), email, password_hash, created_at, updated_at |
| **Workspace** | id (PK), name, created_at |
| **WorkspaceMember** | id (PK), workspace_id (FK), user_id (FK), role, is_subject, joined_at |
| **DiaryEntry** | id (PK), workspace_id (FK), author_id (FK), content, label, status, edited_at, deleted_at, created_at |
| **InviteCode** | id (PK), workspace_id (FK), code, expires_at, created_at |
| **AuditLog** | id (PK), workspace_id (FK), user_id (FK), action, entity, entity_id, timestamp |

---

## 8. Diagrama de Classe

> ℹ️ _Consulte o documento original (PDF) para visualizar o Diagrama de Classe completo._

**Classes identificadas no diagrama:**

| Classe | Atributos principais | Métodos |
|---|---|---|
| **User** | -id, -name, -email, -passwordHash, -createdAt, -updatedAt | +authenticate(), +requestDataDeletion() |
| **Workspace** | -id, -name, -createdAt | +addMember(), +removeMember(), +generateInviteCode() |
| **WorkspaceMember** | -id, -role: MemberRole, -trackedSubject: boolean, -joinedAt | +changeRole() |
| **DailyRecord** | -id, -content, -category: RecordCategory, -status: RecordStatus, -createdAt, -updatedAt, -deletedAt | +edit(), +delete() |
| **InviteCode** | -id, -code, -expiresAt, -createdAt | +validate(), +expire() |
| **AuditLog** | -id, -action, -entity, -entityId, -timestamp | +logAction() |
| **TrackedProfile** | -id, -name, -age, -basicHealthInfo | +updateProfile() |

**Enumerações:**

| Enum | Valores |
|---|---|
| `MemberRole` | ADMIN, MEMBER |
| `RecordCategory` | MEDICATION, MOOD, SYMPTOM, CONSULTATION, OBSERVATION, OTHER |
| `RecordStatus` | ACTIVE, EDITED, DELETED |

---

_Documento elaborado pelo Grupo 10 — UCB, 2026_<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Elo de Cuidado — Documento de Requisitos de Software</h1>
<blockquote>
<p><strong>Grupo:</strong> 10 | <strong>Data:</strong> 18/Abril/2026 | <strong>Instituição:</strong> UCB, 2026</p>
</blockquote>
<hr>
<h2>Sumário</h2>
<ol>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#1-introdu%C3%A7%C3%A3o">Introdução</a>
<ul>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#11-prop%C3%B3sito-do-documento">1.1 Propósito do documento</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#12-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es">1.2 Definições, acrônimos e abreviações</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#13-metodologia-de-elicita%C3%A7%C3%A3o">1.3 Metodologia de elicitação</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#14-refer%C3%AAncia-ao-documento-de-vis%C3%A3o">1.4 Referência ao Documento de Visão</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#2-vis%C3%A3o-geral-dos-requisitos-funcionais">Visão Geral dos Requisitos Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#3-especifica%C3%A7%C3%A3o-dos-requisitos-funcionais">Especificação dos Requisitos Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#4-lista-de-regras-de-neg%C3%B3cio">Lista de Regras de Negócio</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#5-lista-de-requisitos-n%C3%A3o-funcionais">Lista de Requisitos Não Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#6-declara%C3%A7%C3%A3o-de-uso-%C3%A9tico-e-respons%C3%A1vel-de-intelig%C3%AAncia-artificial">Declaração de Uso Ético e Responsável de IA</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#7-diagrama-de-mer">Diagrama de MER</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#8-diagrama-de-classe">Diagrama de Classe</a></li>
</ol>
<hr>
<h2>1. Introdução</h2>
<h3>1.1 Propósito do documento</h3>
<p>O documento tem como objetivo apresentar e organizar os requisitos do sistema <strong>Elo de Cuidado</strong>, servindo como base para o desenvolvimento, testes e evolução da aplicação. A ideia é garantir que todas as funcionalidades e regras de negócio estejam bem definidas, facilitando o entendimento entre todos os envolvidos no projeto.</p>
<hr>
<h3>1.2 Definições, acrônimos e abreviações</h3>

Termo | Definição
-- | --
Workspace | Espaço onde acontece o acompanhamento de uma pessoa, reunindo os membros envolvidos no cuidado.
Sujeito | Pessoa que está sendo acompanhada no workspace.
Membro | Usuário que participa de um workspace.
Administrador | Membro responsável por gerenciar o workspace, como adicionar pessoas e gerar convites.
Entry (Registro) | Anotação feita no diário de saúde.
CRUD | Conjunto de operações básicas do sistema: criar, visualizar, editar e excluir.
LGPD | Lei Geral de Proteção de Dados, responsável por regulamentar o uso de dados pessoais.
AuditLog | Registro das ações importantes realizadas dentro do sistema.
JWT | Padrão de autenticação utilizado para controle de acesso entre cliente e servidor.
SPA | Single Page Application — modelo de aplicação web em que a página é carregada uma vez e atualizada dinamicamente.
ORM | Técnica de mapeamento objeto-relacional usada para comunicação com o banco de dados. No projeto, utiliza-se o Entity Framework.


<hr>
<p><em>Documento elaborado pelo Grupo 10 — UCB, 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Elo de Cuidado — Documento de Requisitos de Software

> **Grupo:** 10 | **Data:** 18/Abril/2026 | **Instituição:** UCB, 2026

---

## Sumário

1. [[Introdução](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#1-introdu%C3%A7%C3%A3o)](#1-introdução)
   - [[1.1 Propósito do documento](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#11-prop%C3%B3sito-do-documento)](#11-propósito-do-documento)
   - [[1.2 Definições, acrônimos e abreviações](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#12-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)](#12-definições-acrônimos-e-abreviações)
   - [[1.3 Metodologia de elicitação](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#13-metodologia-de-elicita%C3%A7%C3%A3o)](#13-metodologia-de-elicitação)
   - [[1.4 Referência ao Documento de Visão](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#14-refer%C3%AAncia-ao-documento-de-vis%C3%A3o)](#14-referência-ao-documento-de-visão)
2. [[Visão Geral dos Requisitos Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#2-vis%C3%A3o-geral-dos-requisitos-funcionais)](#2-visão-geral-dos-requisitos-funcionais)
3. [[Especificação dos Requisitos Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#3-especifica%C3%A7%C3%A3o-dos-requisitos-funcionais)](#3-especificação-dos-requisitos-funcionais)
4. [[Lista de Regras de Negócio](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#4-lista-de-regras-de-neg%C3%B3cio)](#4-lista-de-regras-de-negócio)
5. [[Lista de Requisitos Não Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#5-lista-de-requisitos-n%C3%A3o-funcionais)](#5-lista-de-requisitos-não-funcionais)
6. [[Declaração de Uso Ético e Responsável de IA](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#6-declara%C3%A7%C3%A3o-de-uso-%C3%A9tico-e-respons%C3%A1vel-de-intelig%C3%AAncia-artificial)](#6-declaração-de-uso-ético-e-responsável-de-inteligência-artificial)
7. [[Diagrama de MER](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#7-diagrama-de-mer)](#7-diagrama-de-mer)
8. [[Diagrama de Classe](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#8-diagrama-de-classe)](#8-diagrama-de-classe)

---

## 1. Introdução

### 1.1 Propósito do documento

O documento tem como objetivo apresentar e organizar os requisitos do sistema **Elo de Cuidado**, servindo como base para o desenvolvimento, testes e evolução da aplicação. A ideia é garantir que todas as funcionalidades e regras de negócio estejam bem definidas, facilitando o entendimento entre todos os envolvidos no projeto.

---

### 1.2 Definições, acrônimos e abreviações

| Termo | Definição |
|---|---|
| **Workspace** | Espaço onde acontece o acompanhamento de uma pessoa, reunindo os membros envolvidos no cuidado. |
| **Sujeito** | Pessoa que está sendo acompanhada no workspace. |
| **Membro** | Usuário que participa de um workspace. |
| **Administrador** | Membro responsável por gerenciar o workspace, como adicionar pessoas e gerar convites. |
| **Entry (Registro)** | Anotação feita no diário de saúde. |
| **CRUD** | Conjunto de operações básicas do sistema: criar, visualizar, editar e excluir. |
| **LGPD** | Lei Geral de Proteção de Dados, responsável por regulamentar o uso de dados pessoais. |
| **AuditLog** | Registro das ações importantes realizadas dentro do sistema. |
| **JWT** | Padrão de autenticação utilizado para controle de acesso entre cliente e servidor. |
| **SPA** | Single Page Application — modelo de aplicação web em que a página é carregada uma vez e atualizada dinamicamente. |
| **ORM** | Técnica de mapeamento objeto-relacional usada para comunicação com o banco de dados. No projeto, utiliza-se o Entity Framework. |

---

### 1.3 Metodologia de elicitação

Os requisitos do sistema foram definidos a partir da análise do problema, considerando situações reais de acompanhamento de saúde. Para isso, foram utilizadas as seguintes abordagens:

- Levantamento de necessidades com base no contexto do problema;
- Criação de histórias de usuário para representar as funcionalidades;
- Revisões no processo para ajustar e melhorar os requisitos.

Essas atividades foram realizadas durante a fase inicial do projeto, ajudando a construir uma base para o desenvolvimento.

---

### 1.4 Referência ao Documento de Visão

Este documento está relacionado ao **Documento de Visão** do sistema Elo de Cuidado, onde estão descritos o objetivo da aplicação, o público-alvo e as principais ideias do projeto. Ele serve como referência para garantir que os requisitos aqui estejam alinhados com o propósito do sistema.

---

## 2. Visão Geral dos Requisitos Funcionais

Para este projeto, foi escolhida a abordagem de **Histórias de Usuário**, pois ela facilita descrever o sistema a partir do ponto de vista de quem realmente vai utilizá-lo.

De forma geral, o sistema foi pensado para apoiar o acompanhamento de saúde de maneira colaborativa. As principais funcionalidades envolvem:

- Criação e gerenciamento de workspaces;
- Cadastro e autenticação de usuários;
- Entrada de novos membros por meio de código de convite;
- Registro, edição e exclusão de observações no diário;
- Visualização do histórico de registros;
- Geração de relatórios em PDF;
- Controle de acesso conforme o tipo de usuário;
- Registro de ações importantes para fins de auditoria.

As funcionalidades mais importantes, como login, criação de workspace e registro de entradas, foram priorizadas, pois são essenciais para o funcionamento básico do sistema.

### Tabela de Histórias de Usuário

| ID | Título | Valor de Negócio | Prioridade (MoSCoW) | Estimativa | Dependências |
|---|---|---|---|---|---|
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

## 3. Especificação dos Requisitos Funcionais

---

### HU-01 — Criar workspace

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** um usuário autenticado no sistema,
> **POSSO** criar um workspace de cuidado preenchendo as informações sobre o espaço e o sujeito acompanhado,
> **PARA** iniciar o acompanhamento de saúde de uma pessoa de forma centralizada, organizada e acessível a todos os membros envolvidos no cuidado.

<details>
<summary>📋 Cenário 1: Criação com sucesso</summary>

**DADO** que estou autenticado no sistema e visualizo o painel "Meus Workspaces"
E clico no botão "+ Novo Workspace" no canto superior direito
E o modal de criação é exibido com o formulário em branco
E preencho o campo "Nome do Workspace" com "Cuidados do Sr. João"
E preencho "Nome Completo do Sujeito" com "João Carlos Pereira" e a idade

**QUANDO** clico no botão "Criar Workspace"

**ENTÃO** o sistema cria o workspace com os dados informados
E me define automaticamente como administrador do workspace recém-criado
E fecha o modal e redireciona para a tela interna do workspace, exibindo o painel de registros vazio com a mensagem _"Nenhuma entrada ainda. Clique em + Nova Entrada para começar."_
E exibe uma notificação de sucesso verde no topo da tela: _"Workspace criado com sucesso!"_

</details>

<details>
<summary>📋 Cenário 2: Definição do sujeito acompanhado</summary>

**DADO** que estou no formulário de criação de workspace

**QUANDO** preencho o nome do sujeito e clico do botão em "Criar Workspace"

**ENTÃO** o sistema registra o sujeito como um participante especial do workspace, identificando-o internamente como a pessoa cujo estado de saúde será acompanhado, diferenciando-o dos demais membros
E o nome do sujeito aparece destacado no topo do painel interno do workspace com o ícone de pessoa acompanhada (ícone de coração) ao lado
E o sujeito **NÃO** recebe convite automático — ele só acessa se o administrador gerar um código de convite separadamente (conforme HU-03)

</details>

<details>
<summary>📋 Cenário 3: Dados incompletos</summary>

**DADO** que estou autenticado e abri o modal de criação de workspace
E preencho apenas o "Nome do Workspace" e deixo "Nome do Sujeito" em branco

**QUANDO** clico no botão "Criar Workspace"

**ENTÃO** o sistema impede a criação e mantém o modal aberto
E destaca os campos pendentes com borda vermelha (`#D32F2F`) e exibe abaixo de cada campo a mensagem: _"Este campo é obrigatório."_
E o foco do cursor é movido automaticamente para o primeiro campo pendente

</details>

<details>
<summary>📋 Cenário 4: Nome do Workspace já existente para o mesmo usuário</summary>

**DADO** que já possuo um workspace chamado "Cuidados do Sr. João"
E abro o modal de criação e preencho novamente o nome "Cuidados do Sr. João" com dados diferentes

**QUANDO** clico em "Criar Workspace"

**ENTÃO** o sistema permite a criação, pois workspaces com nomes iguais são permitidos desde que pertençam ao mesmo administrador
E os dois workspaces aparecem listados separadamente na tela inicial, identificados pela data de criação

</details>

<details>
<summary>📋 Cenário 5: Cancelamento da criação</summary>

**DADO** que estou com o modal de criação aberto e parcialmente preenchido

**QUANDO** clico no botão "Cancelar" ou no ícone "X" no canto superior direito do modal

**ENTÃO** o sistema fecha o modal sem salvar nenhum dado
E nenhum workspace é criado
E o painel "Meus Workspaces" permanece inalterado

</details>

> **Regras de Negócio Vinculadas:** RN-001, RN-002, RN-013

---

### HU-02 — Cadastrar e autenticar usuário

**Responsável:** Ludmila Alves

**Descrição:**

> **SENDO** uma pessoa que deseja utilizar o sistema Elo de Cuidado,
> **POSSO** me cadastrar informando meus dados pessoais e criar uma senha, e em seguida realizar login com e-mail e senha,
> **PARA** acessar o sistema de forma segura e gerenciar os workspaces dos quais faço parte.

<details>
<summary>📋 Cenário 1: Cadastro com sucesso</summary>

**DADO** que estou na tela de boas-vindas e clico em "Criar Conta"
E preencho "Nome Completo" com "Ana Paula Ferreira"
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "Senha@2026" (a barra de força exibe "Forte" em verde)
E preencho "Confirmar Senha" com "Senha@2026"

**QUANDO** clico no botão "Cadastrar"

**ENTÃO** o sistema valida os dados, cria minha conta e gera um token JWT de autenticação
E redireciona para a tela inicial exibindo a mensagem: _"Bem-vinda(o), Ana Paula! Crie seu primeiro workspace para começar."_

</details>

<details>
<summary>📋 Cenário 2: Login com sucesso</summary>

**DADO** que estou na tela de boas-vindas e clico em "Já tenho uma conta — Entrar"
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "Senha@2026"

**QUANDO** clico no botão "Entrar"

**ENTÃO** o sistema autentica meu acesso via token JWT e armazena o token na sessão do navegador
E redireciona para a tela inicial exibindo a lista de workspaces dos quais faço parte

</details>

<details>
<summary>📋 Cenário 3: Senha incorreta</summary>

**DADO** que estou na tela de login e preencho a senha errada

**QUANDO** clico em "Entrar"

**ENTÃO** o sistema exibe a mensagem de erro em vermelho: _"E-mail ou senha incorretos. Verifique seus dados e tente novamente."_
E o campo Senha é esvaziado automaticamente
E após **5 tentativas consecutivas com falha**, a conta é bloqueada por 15 minutos com a mensagem: _"Muitas tentativas incorretas. Tente novamente em 15 minutos."_

</details>

<details>
<summary>📋 Cenário 4: Campos obrigatórios em branco</summary>

**DADO** que deixo um ou mais campos obrigatórios sem preencher

**QUANDO** clico no botão "Cadastrar" ou "Entrar"

**ENTÃO** o sistema bloqueia o envio do formulário sem fazer requisição ao servidor
E destaca os campos vazios com borda vermelha e exibe: _"Este campo é obrigatório."_

</details>

<details>
<summary>📋 Cenário 5: Senhas não coincidem no cadastro</summary>

**ENTÃO** o sistema exibe: _"As senhas não coincidem. Por favor, verifique."_
E ambos os campos de senha são destacados com borda vermelha
E a conta não é criada

</details>

<details>
<summary>📋 Cenário 6: E-mail já cadastrado</summary>

**ENTÃO** o sistema exibe: _"Este e-mail já está em uso. Faça login ou recupere sua senha."_
E nenhuma nova conta é criada

</details>

<details>
<summary>📋 Cenário 7: Formato de e-mail inválido</summary>

**ENTÃO** o sistema exibe: _"Informe um endereço de e-mail válido."_
E o campo é destacado com borda vermelha

</details>

> **Regras de Negócio Vinculadas:** RN-013, RN-009

---

### HU-03 — Entrar por convite

**Responsável:** Anna Júlia

**Descrição:**

> **SENDO** usuário autenticado no sistema,
> **POSSO** inserir um código de convite gerado pelo administrador para ingressar em um workspace existente,
> **PARA** participar do acompanhamento colaborativo de saúde do sujeito, com acesso aos registros e ao histórico do workspace.

<details>
<summary>📋 Cenário 1: Ingresso com código válido</summary>

**DADO** que recebi o código "ELC-38XZ" do administrador

**QUANDO** preencho o campo "Código de Convite" e clico em "Confirmar"

**ENTÃO** o sistema valida o código (dentro do prazo de 24h) e me adiciona como membro
E exibe a notificação: _"Você foi adicionado ao workspace Cuidados da Vovó Rosa!"_
E o workspace aparece imediatamente na minha lista e sou redirecionado para ele

</details>

<details>
<summary>📋 Cenário 2: Código expirado (prazo de 24h vencido)</summary>

**ENTÃO** o sistema exibe em laranja: _"Este código de convite expirou. Solicite um novo código ao administrador do workspace."_

</details>

<details>
<summary>📋 Cenário 3: Código inexistente ou com erro de digitação</summary>

**ENTÃO** o sistema exibe em vermelho: _"Código inválido. Verifique se o código foi digitado corretamente e tente novamente."_

</details>

<details>
<summary>📋 Cenário 4: Usuário já é membro do workspace</summary>

**ENTÃO** o sistema exibe em azul: _"Você já é membro deste workspace."_
E meu vínculo com o workspace não é duplicado

</details>

<details>
<summary>📋 Cenário 5: Campo de código em branco</summary>

**ENTÃO** o sistema bloqueia a submissão e exibe: _"Este campo é obrigatório."_

</details>

> **Regras de Negócio Vinculadas:** RN-004, RN-005, RN-001, RN-003

---

### HU-04 — Registrar entrada no diário

**Responsável:** Ana Júlia

**Descrição:**

> **SENDO** membro de um workspace,
> **POSSO** registrar uma observação de saúde no diário do workspace, preenchendo categoria, descrição e data do ocorrido,
> **PARA** manter o histórico de saúde do sujeito acompanhado sempre atualizado, preciso e acessível.

<details>
<summary>📋 Cenário 1: Registro com sucesso</summary>

**QUANDO** preencho Categoria, Título e Descrição e clico em "Salvar Entrada"

**ENTÃO** o sistema salva o registro vinculando-o ao meu usuário como autor e registra o timestamp exato de criação
E fecha o modal e exibe: _"Entrada registrada com sucesso!"_
E o novo card aparece no topo do painel do histórico com: tag de categoria, título, autor, data/hora e os primeiros 100 caracteres da descrição com "... ver mais"

</details>

<details>
<summary>📋 Cenário 2: Campos obrigatórios não preenchidos</summary>

**ENTÃO** o sistema impede o salvamento e destaca os campos Título e Descrição com borda vermelha e exibe: _"Este campo é obrigatório."_

</details>

<details>
<summary>📋 Cenário 3: Associação automática ao autor e timestamp</summary>

**ENTÃO** o sistema registra automaticamente o usuário como autor da entrada e o timestamp do servidor
E essas informações **não podem ser editadas manualmente** por nenhum membro, garantindo a integridade e rastreabilidade do histórico

</details>

<details>
<summary>📋 Cenário 4: Seleção de categoria</summary>

**ENTÃO** o sistema persiste a entrada com a categoria selecionada
E o card no histórico exibe uma tag colorida com o nome da categoria
E o filtro de categoria em HU-08 passa a listar esta entrada ao selecionar a categoria correspondente

</details>

> **Regras de Negócio Vinculadas:** RN-013

---

### HU-05 — Solicitar exclusão de dados (LGPD)

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** usuário cadastrado no sistema,
> **POSSO** solicitar a exclusão completa e irreversível de todos os meus dados pessoais,
> **PARA** exercer meu direito à privacidade e ao esquecimento conforme a **LGPD (Lei nº 13.709/2018)**.

<details>
<summary>📋 Cenário 1: Exclusão solicitada e confirmada com sucesso</summary>

**DADO** que acesso "Minha Conta" > "Privacidade e Dados" e confirmo nas duas etapas do modal

**ENTÃO** o sistema remove todos os meus dados pessoais (nome, e-mail, senha), registros de autoria e vínculos de workspace de forma **irreversível**
E encerra minha sessão imediatamente e invalida o token JWT
E redireciona para a tela de boas-vindas com a mensagem: _"Sua conta e todos os dados associados foram removidos com sucesso. Obrigado por usar o Elo de Cuidado."_

</details>

<details>
<summary>📋 Cenário 2: Cancelamento da solicitação</summary>

**QUANDO** clico em "Cancelar" ou no ícone "X" do modal

**ENTÃO** o sistema fecha o modal sem realizar nenhuma alteração

</details>

<details>
<summary>📋 Cenário 3: Usuário é administrador de workspace ativo</summary>

**ENTÃO** o sistema interrompe o fluxo e exibe em laranja: _"Você é administrador de um ou mais workspaces com membros ativos. Transfira a administração para outro membro antes de prosseguir com a exclusão da conta."_
E a exclusão da conta permanece **bloqueada** até que a transferência seja concluída

</details>

> **Regras de Negócio Vinculadas:** RN-011, RN-012, RN-001

---

### HU-06 — Editar registro

**Responsável:** Dérick Rangel

**Descrição:**

> **SENDO** autor de um registro no diário,
> **POSSO** editar o conteúdo da minha entrada alterando os campos de categoria, título e descrição,
> **PARA** corrigir informações registradas de forma incorreta sem precisar excluir e recriar o registro.

<details>
<summary>📋 Cenário 1: Edição com sucesso</summary>

**QUANDO** clico no ícone de lápis no card, altero o conteúdo e clico em "Salvar Alterações"

**ENTÃO** o sistema substitui o conteúdo anterior pelo novo
E o card passa a exibir a tag cinza _"Editado em [data/hora]"_ abaixo do nome do autor
E a ação é registrada automaticamente no AuditLog com: nome do responsável, tipo de ação, identificação do registro e momento exato da alteração
E exibe a notificação azul: _"Registro atualizado com sucesso!"_

</details>

<details>
<summary>📋 Cenário 2: Tentativa de edição por outro membro</summary>

**ENTÃO** o ícone de lápis **não é exibido** para membros que não são autores do registro
E caso haja tentativa de acesso forçado via requisição, o sistema retorna erro **403**: _"Você não tem permissão para editar este registro."_

</details>

<details>
<summary>📋 Cenário 3: Campos obrigatórios vazios após edição</summary>

**ENTÃO** o sistema impede o salvamento e destaca o campo com borda vermelha: _"Este campo não pode ficar vazio."_

</details>

<details>
<summary>📋 Cenário 4: Cancelamento da edição</summary>

**ENTÃO** o sistema exibe o alerta: _"Deseja descartar as alterações? As modificações não salvas serão perdidas."_
E se confirmar "Descartar", o modal é fechado e o registro permanece com o conteúdo original

</details>

> **Regras de Negócio Vinculadas:** RN-008, RN-010

---

### HU-07 — Excluir registro

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** autor de uma entrada ou administrador do workspace,
> **POSSO** excluir um registro do diário mediante confirmação,
> **PARA** manter a confiabilidade e a relevância do histórico de saúde do sujeito.

<details>
<summary>📋 Cenário 1: Exclusão pelo autor com sucesso</summary>

**QUANDO** clico no ícone de lixeira e confirmo no modal

**ENTÃO** o sistema marca o registro como excluído, registrando o timestamp exato do servidor
E o card desaparece imediatamente do painel do histórico para todos os membros
E exibe: _"Registro excluído com sucesso."_

</details>

<details>
<summary>📋 Cenário 2: Exclusão pelo administrador</summary>

**ENTÃO** o sistema registra automaticamente no AuditLog: nome do responsável, identificação do registro, nome do autor original e momento exato da exclusão
E exibe: _"Registro excluído pelo administrador."_

</details>

<details>
<summary>📋 Cenário 3: Tentativa por membro sem permissão</summary>

**ENTÃO** o ícone de lixeira **não é exibido** para membros sem permissão
E caso haja tentativa de acesso forçado, o sistema retorna acesso negado: _"Você não tem permissão para excluir este registro."_

</details>

<details>
<summary>📋 Cenário 4: Cancelamento da exclusão</summary>

**ENTÃO** o sistema fecha o modal sem realizar nenhuma alteração e o registro permanece visível

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-007, RN-010

---

### HU-08 — Visualizar histórico

**Responsável:** Letícia Rodrigues

**Descrição:**

> **SENDO** membro de um workspace,
> **POSSO** visualizar o histórico completo de todas as entradas do diário, aplicando filtros por categoria e autor,
> **PARA** acompanhar a evolução do estado de saúde do sujeito ao longo do tempo.

<details>
<summary>📋 Cenário 1: Histórico com registros</summary>

**ENTÃO** o sistema carrega e exibe os cards em ordem do mais recente para o mais antigo
E o contador exibe "Exibindo X de Y registros"
E registros com status `deleted` **NÃO** aparecem na listagem

</details>

<details>
<summary>📋 Cenário 2: Histórico vazio</summary>

**ENTÃO** o sistema exibe a mensagem: _"Nenhuma entrada registrada ainda. Clique em + Nova Entrada para começar o acompanhamento."_
E o botão "+ Nova Entrada" é exibido em destaque verde

</details>

<details>
<summary>📋 Cenário 3: Filtro por categoria aplicado</summary>

**ENTÃO** o sistema recarrega a lista exibindo apenas os registros com a categoria selecionada
E o contador é atualizado corretamente

</details>

<details>
<summary>📋 Cenário 4: Filtro por autor aplicado</summary>

**ENTÃO** o sistema exibe apenas os registros criados pelo autor selecionado
E o contador é atualizado corretamente

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-013

---

### HU-09 — Gerar Relatório em PDF

**Responsável:** Maria Sabrina Pinho

**Descrição:**

> **SENDO** membro do workspace,
> **POSSO** gerar um relatório em PDF do histórico de registros, definindo período e categorias a incluir,
> **PARA** compartilhar informações de saúde do sujeito com médicos, fisioterapeutas ou familiares que não têm acesso ao sistema.

<details>
<summary>📋 Cenário 1: Geração com sucesso</summary>

**QUANDO** defino o período, categorias e clico em "Gerar e Baixar PDF"

**ENTÃO** o sistema exibe a animação de carregamento: _"Gerando relatório..."_
E em no máximo **10 segundos**, o download é iniciado automaticamente com nome no formato:
`EloDeCuidado_[NomeWorkspace]_[DataInicio]_[DataFim].pdf`

O PDF contém:
- Capa com nome do workspace, nome do sujeito e período
- Lista de registros com tag de categoria, título, autor, data/hora e descrição completa
- Rodapé com data de geração do relatório

</details>

<details>
<summary>📋 Cenário 2: Nenhum registro encontrado</summary>

**ENTÃO** o sistema exibe: _"Nenhum registro encontrado para os filtros selecionados. Ajuste o período ou as categorias e tente novamente."_
E nenhum arquivo PDF é gerado
E o painel de configuração permanece aberto para ajuste

</details>

<details>
<summary>📋 Cenário 3: Campos de período obrigatórios em branco</summary>

**ENTÃO** o sistema destaca o campo com borda vermelha e exibe: _"Informe a data de início do período."_
E nenhuma geração de PDF é iniciada

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-013

---

### HU-10 — Redefinir senha de membro

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** um administrador de workspace,
> **POSSO** redefinir a senha de qualquer membro do meu workspace,
> **PARA** recuperar o acesso ao sistema sem depender de suporte técnico externo.

<details>
<summary>📋 Cenário 1: Redefinição pelo administrador com sucesso</summary>

**QUANDO** clico em "Enviar Link" nas configurações do membro

**ENTÃO** o sistema envia um e-mail de redefinição ao membro com link temporário válido por **1 hora**
E exibe a notificação azul: _"Link de redefinição enviado para [email]."_

</details>

<details>
<summary>📋 Cenário 2: Acesso ao link de redefinição válido</summary>

**QUANDO** o membro clica no link dentro do prazo de 1 hora e define a nova senha

**ENTÃO** o sistema atualiza a senha, invalida o link e invalida todas as sessões ativas anteriores
E redireciona para a tela de login com: _"Senha atualizada com sucesso! Faça login com sua nova senha."_

</details>

<details>
<summary>📋 Cenário 3: Link de redefinição expirado</summary>

**ENTÃO** o sistema exibe: _"Este link expirou ou já foi utilizado. Por segurança, cada link de redefinição é válido por 1 hora e para um único uso."_
E exibe o botão "Solicitar Novo Link"

</details>

> **Regras de Negócio Vinculadas:** RN-009

---

### HU-11 — Registrar observações como sujeito

**Responsável:** Letícia Rodrigues

**Descrição:**

> **SENDO** sujeito acompanhado em um workspace,
> **POSSO** registrar minhas próprias observações sobre meu estado de saúde usando o mesmo formulário disponível aos demais membros,
> **PARA** contribuir ativamente com o histórico colaborativo a partir da minha perspectiva pessoal.

<details>
<summary>📋 Cenário 1: Registro com sucesso pelo sujeito</summary>

**QUANDO** o sujeito preenche e salva uma entrada

**ENTÃO** o sistema salva a entrada associada ao perfil do sujeito
E o card no histórico é exibido com **borda dourada** e a identificação **"Perspectiva do Sujeito"**, diferenciando visualmente para todos os membros
E todos os membros do workspace visualizam a entrada no histórico

</details>

<details>
<summary>📋 Cenário 2: Campos obrigatórios não preenchidos</summary>

**ENTÃO** a validação é idêntica à aplicada para os demais membros (HU-04, Cenário 2)

</details>

<details>
<summary>📋 Cenário 3: Edição e exclusão das próprias entradas pelo sujeito</summary>

**ENTÃO** o ícone de lápis e o ícone de lixeira são exibidos no card, pois o sujeito é o autor
E pode editar e excluir suas próprias entradas seguindo os mesmos fluxos de HU-06 e HU-07

</details>

> **Regras de Negócio Vinculadas:** RN-002, RN-013

---

### HU-12 — Criar workspace pessoal

**Responsável:** Ludmila Alves

**Descrição:**

> **SENDO** usuário que deseja acompanhar sua própria saúde,
> **POSSO** criar um workspace onde sou simultaneamente administrador e sujeito acompanhado,
> **PARA** registrar e organizar informações sobre meu próprio estado de saúde ao longo do tempo.

<details>
<summary>📋 Cenário 1: Criação do workspace pessoal com sucesso</summary>

**DADO** que seleciono "Para mim mesmo (Workspace Pessoal)" e o campo "Nome do Sujeito" é preenchido automaticamente com meu nome (bloqueado para edição)

**QUANDO** preencho o nome do workspace e clico em "Criar Workspace"

**ENTÃO** o sistema me define como administrador e também como sujeito acompanhado
E redireciona para a tela interna com: _"Workspace pessoal criado! Você é o administrador e o sujeito acompanhado deste espaço."_

</details>

<details>
<summary>📋 Cenário 2: Compartilhamento com outro usuário</summary>

**ENTÃO** o convidado ingressa como membro com papel padrão
E o workspace passa a funcionar de forma colaborativa sem alterar meu papel de sujeito acompanhado

</details>

<details>
<summary>📋 Cenário 3: Nome do workspace em branco</summary>

**ENTÃO** o sistema bloqueia a criação e exibe: _"Este campo é obrigatório."_
E o campo de sujeito permanece bloqueado e preenchido automaticamente

</details>

<details>
<summary>📋 Cenário 4: Visualização do workspace pessoal na lista inicial</summary>

**ENTÃO** o workspace aparece na lista com ícone especial de pessoa (indicando que sou o sujeito)
E um badge **"Workspace Pessoal"** é exibido abaixo do nome para distingui-lo dos demais

</details>

> **Regras de Negócio Vinculadas:** RN-001, RN-002, RN-003

---

## 4. Lista de Regras de Negócio

| ID | Nome | Descrição | Impacto |
|---|---|---|---|
| **RN-001** | Administrador do Workspace | Ao criar um workspace, o usuário criador assume automaticamente o papel de administrador. Cada workspace possui exatamente um administrador responsável. | HU-01, HU-03 |
| **RN-002** | Sujeito Acompanhado | Cada workspace deve possuir exatamente um sujeito acompanhado, representado por um membro com a flag `is_subject` ativa. | HU-01 |
| **RN-003** | Participação em Múltiplos Workspaces | Um usuário pode participar de vários workspaces com a mesma conta, assumindo papéis diferentes em cada um. | HU-03, HU-12 |
| **RN-004** | Acesso por Convite | O acesso a um workspace ocorre exclusivamente por convite, por meio de código gerado pelo administrador com prazo de expiração de 24 horas. | HU-03 |
| **RN-005** | Validade do Código de Convite | Códigos de convite expirados não podem ser utilizados. Um novo código deve ser gerado pelo administrador para substituí-lo. | HU-03 |
| **RN-006** | Exclusão Lógica de Registros | Registros excluídos não são removidos fisicamente do banco de dados; recebem status `deleted` e timestamp de exclusão. O conteúdo original é preservado para fins de auditoria. | HU-07, HU-08 |
| **RN-007** | Permissão de Exclusão de Registros | Apenas o autor do registro ou o administrador do workspace podem excluir entradas do diário. Outros membros não possuem essa permissão. | HU-07 |
| **RN-008** | Edição de Registros | A edição substitui o conteúdo anterior sem histórico de versões, registrando o status `edited` e o timestamp da alteração. Apenas o autor pode editar seu próprio registro. | HU-06 |
| **RN-009** | Recuperação de Senha | Apenas administradores possuem recuperação de senha por iniciativa própria. Usuários comuns têm suas senhas redefinidas pelo administrador do workspace. | HU-10 |
| **RN-010** | Registro de Auditoria | Toda ação sensível (edição e exclusão de registros e remoção de membros) deve ser registrada na tabela AuditLog com identificação do usuário responsável, entidade afetada e timestamp da ação. | HU-06, HU-07 |
| **RN-011** | Direito ao Esquecimento (LGPD) | O sistema deve permitir a exclusão completa e irreversível dos dados de um usuário mediante solicitação. A operação não pode ser desfeita. | HU-05 |
| **RN-012** | Exclusão de Workspace | Ao deletar um workspace ou quando o administrador sai sem transferir a administração, todos os dados associados são removidos permanentemente. | HU-01, HU-05 |
| **RN-013** | Autenticação Obrigatória | O acesso ao sistema e aos dados dos workspaces só pode ser realizado por usuários autenticados. Requisições sem token válido são rejeitadas. | HU-02 |

---

## 5. Lista de Requisitos Não Funcionais

### RNF-001 — Desempenho: Tempo de Resposta

- **Descrição:** O sistema deve responder às principais operações (login, criação de registro e visualização do histórico) em até 150 ms em condições normais de uso (até 100 usuários simultâneos).
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Testes via aba Network do navegador e chamadas via API (Swagger).
- **Critério de aceitação:** Pelo menos 90% das requisições devem ter tempo de resposta igual ou inferior a 150 ms.

### RNF-002 — Segurança: Controle de Acesso

- **Descrição:** O sistema deve garantir que usuários só acessem dados dos workspaces dos quais fazem parte, impedindo acessos não autorizados.
- **Classificação:** Segurança
- **Método de verificação:** Testes manuais de tentativa de acesso indevido e revisão de código dos endpoints.
- **Critério de aceitação:** Nenhum usuário consegue acessar dados de outro workspace sem permissão.

### RNF-003 — Segurança: Autenticação Obrigatória

- **Descrição:** O sistema deve exigir autenticação para acesso a qualquer funcionalidade ou dado sensível.
- **Classificação:** Segurança
- **Método de verificação:** Testes manuais tentando acessar rotas sem autenticação.
- **Critério de aceitação:** Todas as rotas protegidas retornam erro ao serem acessadas sem login.

### RNF-004 — Usabilidade: Facilidade de Uso

- **Descrição:** O sistema deve oferecer interface acessível para idosos, com botões de tamanho adequado, bom contraste de cores e navegação simplificada.
- **Classificação:** Usabilidade
- **Método de verificação:** Testes manuais com foco em acessibilidade visual e de navegação.
- **Critério de aceitação:** Todos os elementos interativos principais são acionáveis sem dificuldade e o contraste atende ao mínimo recomendado (WCAG AA).

### RNF-005 — Confiabilidade: Persistência de Dados

- **Descrição:** O sistema não deve perder registros confirmados, mesmo após reinicialização dos containers. O sistema deve realizar backups automáticos periódicos para garantir a recuperação dos dados em caso de falha.
- **Classificação:** Confiabilidade
- **Método de verificação:** Testes em ambiente Docker com reinicialização do sistema.
- **Critério de aceitação:** Todos os dados previamente salvos permanecem disponíveis após reinício. Backups são gerados automaticamente e permitem restauração dos dados.

### RNF-006 — Segurança: Auditoria de Ações

- **Descrição:** Toda ação sensível (edição, exclusão de registros e remoção de membros) deve ser registrada com usuário, ação e data/hora.
- **Classificação:** Segurança
- **Método de verificação:** Verificação direta na tabela de auditoria após execução das ações.
- **Critério de aceitação:** 100% das ações sensíveis realizadas possuem registro correspondente.

### RNF-007 — Manutenibilidade: Organização do Código

- **Descrição:** O sistema deve manter separação clara entre camadas (controller, service e repository), facilitando manutenção e evolução.
- **Classificação:** Manutenibilidade
- **Método de verificação:** Revisão de código durante pull requests.
- **Critério de aceitação:** Todas as funcionalidades seguem a separação de camadas definida.

### RNF-008 — Eficiência: Uso de Recursos

- **Descrição:** O sistema não deve apresentar vazamentos de memória durante uso contínuo de até 30 minutos.
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Monitoramento de uso de memória durante execução contínua.
- **Critério de aceitação:** Uso de memória permanece estável sem crescimento anormal.

### RNF-009 — Portabilidade: Ambiente Conteinerizado

- **Descrição:** O sistema deve ser executável em diferentes ambientes utilizando Docker.
- **Classificação:** Portabilidade
- **Método de verificação:** Execução do sistema em diferentes máquinas utilizando containers.
- **Critério de aceitação:** O sistema inicia e funciona corretamente em qualquer ambiente com Docker instalado.

### RNF-010 — Compatibilidade: Navegadores

- **Descrição:** O sistema deve funcionar corretamente nos principais navegadores modernos (Chrome, Edge e Firefox).
- **Classificação:** Compatibilidade
- **Método de verificação:** Testes manuais em diferentes navegadores.
- **Critério de aceitação:** Todas as funcionalidades principais operam sem erros nos navegadores testados.

### RNF-011 — Disponibilidade

- **Descrição:** O sistema deve estar disponível pelo menos **99,98%** do tempo.
- **Classificação:** Confiabilidade
- **Método de verificação:** Monitoramento de uptime em ambiente de produção.
- **Critério de aceitação:** Tempo de indisponibilidade não ultrapassa aproximadamente 1h45min por ano.

### RNF-012 — Escalabilidade

- **Descrição:** O sistema deve suportar entre 100 e 1.000 usuários simultâneos sem perda de desempenho.
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Testes de carga simulando 1.000 acessos simultâneos.
- **Critério de aceitação:** O sistema mantém tempo de resposta dentro do limite definido no RNF-001 com até 1.000 usuários simultâneos.

---

## 6. Declaração de Uso Ético e Responsável de Inteligência Artificial

Durante a elaboração deste documento, foram utilizadas as ferramentas **ChatGPT (OpenAI)** e **Claude (Anthropic)** como apoio na organização e melhoria da escrita. Todo o conteúdo foi revisado pelos integrantes do grupo, que são responsáveis pela veracidade das informações.

A IA foi utilizada apenas como apoio, não substituindo o trabalho do grupo, mantendo a integridade acadêmica.

---

## 7. Diagrama de MER

> ℹ️ _Consulte o documento original (PDF) para visualizar o Diagrama de MER completo._

**Entidades identificadas no diagrama:**

| Entidade | Campos principais |
|---|---|
| **User** | id (PK), email, password_hash, created_at, updated_at |
| **Workspace** | id (PK), name, created_at |
| **WorkspaceMember** | id (PK), workspace_id (FK), user_id (FK), role, is_subject, joined_at |
| **DiaryEntry** | id (PK), workspace_id (FK), author_id (FK), content, label, status, edited_at, deleted_at, created_at |
| **InviteCode** | id (PK), workspace_id (FK), code, expires_at, created_at |
| **AuditLog** | id (PK), workspace_id (FK), user_id (FK), action, entity, entity_id, timestamp |

---

## 8. Diagrama de Classe

> ℹ️ _Consulte o documento original (PDF) para visualizar o Diagrama de Classe completo._

**Classes identificadas no diagrama:**

| Classe | Atributos principais | Métodos |
|---|---|---|
| **User** | -id, -name, -email, -passwordHash, -createdAt, -updatedAt | +authenticate(), +requestDataDeletion() |
| **Workspace** | -id, -name, -createdAt | +addMember(), +removeMember(), +generateInviteCode() |
| **WorkspaceMember** | -id, -role: MemberRole, -trackedSubject: boolean, -joinedAt | +changeRole() |
| **DailyRecord** | -id, -content, -category: RecordCategory, -status: RecordStatus, -createdAt, -updatedAt, -deletedAt | +edit(), +delete() |
| **InviteCode** | -id, -code, -expiresAt, -createdAt | +validate(), +expire() |
| **AuditLog** | -id, -action, -entity, -entityId, -timestamp | +logAction() |
| **TrackedProfile** | -id, -name, -age, -basicHealthInfo | +updateProfile() |

**Enumerações:**

| Enum | Valores |
|---|---|
| `MemberRole` | ADMIN, MEMBER |
| `RecordCategory` | MEDICATION, MOOD, SYMPTOM, CONSULTATION, OBSERVATION, OTHER |
| `RecordStatus` | ACTIVE, EDITED, DELETED |

---

_Documento elaborado pelo Grupo 10 — UCB, 2026_<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Elo de Cuidado — Documento de Requisitos de Software</h1>
<blockquote>
<p><strong>Grupo:</strong> 10 | <strong>Data:</strong> 18/Abril/2026 | <strong>Instituição:</strong> UCB, 2026</p>
</blockquote>
<hr>
<h2>Sumário</h2>
<ol>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#1-introdu%C3%A7%C3%A3o">Introdução</a>
<ul>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#11-prop%C3%B3sito-do-documento">1.1 Propósito do documento</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#12-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es">1.2 Definições, acrônimos e abreviações</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#13-metodologia-de-elicita%C3%A7%C3%A3o">1.3 Metodologia de elicitação</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#14-refer%C3%AAncia-ao-documento-de-vis%C3%A3o">1.4 Referência ao Documento de Visão</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#2-vis%C3%A3o-geral-dos-requisitos-funcionais">Visão Geral dos Requisitos Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#3-especifica%C3%A7%C3%A3o-dos-requisitos-funcionais">Especificação dos Requisitos Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#4-lista-de-regras-de-neg%C3%B3cio">Lista de Regras de Negócio</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#5-lista-de-requisitos-n%C3%A3o-funcionais">Lista de Requisitos Não Funcionais</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#6-declara%C3%A7%C3%A3o-de-uso-%C3%A9tico-e-respons%C3%A1vel-de-intelig%C3%AAncia-artificial">Declaração de Uso Ético e Responsável de IA</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#7-diagrama-de-mer">Diagrama de MER</a></li>
<li><a href="https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#8-diagrama-de-classe">Diagrama de Classe</a></li>
</ol>
<hr>
<h2>1. Introdução</h2>
<h3>1.1 Propósito do documento</h3>
<p>O documento tem como objetivo apresentar e organizar os requisitos do sistema <strong>Elo de Cuidado</strong>, servindo como base para o desenvolvimento, testes e evolução da aplicação. A ideia é garantir que todas as funcionalidades e regras de negócio estejam bem definidas, facilitando o entendimento entre todos os envolvidos no projeto.</p>
<hr>
<h3>1.2 Definições, acrônimos e abreviações</h3>

Termo | Definição
-- | --
Workspace | Espaço onde acontece o acompanhamento de uma pessoa, reunindo os membros envolvidos no cuidado.
Sujeito | Pessoa que está sendo acompanhada no workspace.
Membro | Usuário que participa de um workspace.
Administrador | Membro responsável por gerenciar o workspace, como adicionar pessoas e gerar convites.
Entry (Registro) | Anotação feita no diário de saúde.
CRUD | Conjunto de operações básicas do sistema: criar, visualizar, editar e excluir.
LGPD | Lei Geral de Proteção de Dados, responsável por regulamentar o uso de dados pessoais.
AuditLog | Registro das ações importantes realizadas dentro do sistema.
JWT | Padrão de autenticação utilizado para controle de acesso entre cliente e servidor.
SPA | Single Page Application — modelo de aplicação web em que a página é carregada uma vez e atualizada dinamicamente.
ORM | Técnica de mapeamento objeto-relacional usada para comunicação com o banco de dados. No projeto, utiliza-se o Entity Framework.


<hr>
<p><em>Documento elaborado pelo Grupo 10 — UCB, 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Elo de Cuidado — Documento de Requisitos de Software

> **Grupo:** 10 | **Data:** 18/Abril/2026 | **Instituição:** UCB, 2026

---

## Sumário

1. [[Introdução](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#1-introdu%C3%A7%C3%A3o)](#1-introdução)
   - [[1.1 Propósito do documento](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#11-prop%C3%B3sito-do-documento)](#11-propósito-do-documento)
   - [[1.2 Definições, acrônimos e abreviações](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#12-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)](#12-definições-acrônimos-e-abreviações)
   - [[1.3 Metodologia de elicitação](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#13-metodologia-de-elicita%C3%A7%C3%A3o)](#13-metodologia-de-elicitação)
   - [[1.4 Referência ao Documento de Visão](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#14-refer%C3%AAncia-ao-documento-de-vis%C3%A3o)](#14-referência-ao-documento-de-visão)
2. [[Visão Geral dos Requisitos Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#2-vis%C3%A3o-geral-dos-requisitos-funcionais)](#2-visão-geral-dos-requisitos-funcionais)
3. [[Especificação dos Requisitos Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#3-especifica%C3%A7%C3%A3o-dos-requisitos-funcionais)](#3-especificação-dos-requisitos-funcionais)
4. [[Lista de Regras de Negócio](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#4-lista-de-regras-de-neg%C3%B3cio)](#4-lista-de-regras-de-negócio)
5. [[Lista de Requisitos Não Funcionais](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#5-lista-de-requisitos-n%C3%A3o-funcionais)](#5-lista-de-requisitos-não-funcionais)
6. [[Declaração de Uso Ético e Responsável de IA](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#6-declara%C3%A7%C3%A3o-de-uso-%C3%A9tico-e-respons%C3%A1vel-de-intelig%C3%AAncia-artificial)](#6-declaração-de-uso-ético-e-responsável-de-inteligência-artificial)
7. [[Diagrama de MER](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#7-diagrama-de-mer)](#7-diagrama-de-mer)
8. [[Diagrama de Classe](https://claude.ai/chat/ef03da0f-4281-4d43-9c7f-354c47dae034#8-diagrama-de-classe)](#8-diagrama-de-classe)

---

## 1. Introdução

### 1.1 Propósito do documento

O documento tem como objetivo apresentar e organizar os requisitos do sistema **Elo de Cuidado**, servindo como base para o desenvolvimento, testes e evolução da aplicação. A ideia é garantir que todas as funcionalidades e regras de negócio estejam bem definidas, facilitando o entendimento entre todos os envolvidos no projeto.

---

### 1.2 Definições, acrônimos e abreviações

| Termo | Definição |
|---|---|
| **Workspace** | Espaço onde acontece o acompanhamento de uma pessoa, reunindo os membros envolvidos no cuidado. |
| **Sujeito** | Pessoa que está sendo acompanhada no workspace. |
| **Membro** | Usuário que participa de um workspace. |
| **Administrador** | Membro responsável por gerenciar o workspace, como adicionar pessoas e gerar convites. |
| **Entry (Registro)** | Anotação feita no diário de saúde. |
| **CRUD** | Conjunto de operações básicas do sistema: criar, visualizar, editar e excluir. |
| **LGPD** | Lei Geral de Proteção de Dados, responsável por regulamentar o uso de dados pessoais. |
| **AuditLog** | Registro das ações importantes realizadas dentro do sistema. |
| **JWT** | Padrão de autenticação utilizado para controle de acesso entre cliente e servidor. |
| **SPA** | Single Page Application — modelo de aplicação web em que a página é carregada uma vez e atualizada dinamicamente. |
| **ORM** | Técnica de mapeamento objeto-relacional usada para comunicação com o banco de dados. No projeto, utiliza-se o Entity Framework. |

---

### 1.3 Metodologia de elicitação

Os requisitos do sistema foram definidos a partir da análise do problema, considerando situações reais de acompanhamento de saúde. Para isso, foram utilizadas as seguintes abordagens:

- Levantamento de necessidades com base no contexto do problema;
- Criação de histórias de usuário para representar as funcionalidades;
- Revisões no processo para ajustar e melhorar os requisitos.

Essas atividades foram realizadas durante a fase inicial do projeto, ajudando a construir uma base para o desenvolvimento.

---

### 1.4 Referência ao Documento de Visão

Este documento está relacionado ao **Documento de Visão** do sistema Elo de Cuidado, onde estão descritos o objetivo da aplicação, o público-alvo e as principais ideias do projeto. Ele serve como referência para garantir que os requisitos aqui estejam alinhados com o propósito do sistema.

---

## 2. Visão Geral dos Requisitos Funcionais

Para este projeto, foi escolhida a abordagem de **Histórias de Usuário**, pois ela facilita descrever o sistema a partir do ponto de vista de quem realmente vai utilizá-lo.

De forma geral, o sistema foi pensado para apoiar o acompanhamento de saúde de maneira colaborativa. As principais funcionalidades envolvem:

- Criação e gerenciamento de workspaces;
- Cadastro e autenticação de usuários;
- Entrada de novos membros por meio de código de convite;
- Registro, edição e exclusão de observações no diário;
- Visualização do histórico de registros;
- Geração de relatórios em PDF;
- Controle de acesso conforme o tipo de usuário;
- Registro de ações importantes para fins de auditoria.

As funcionalidades mais importantes, como login, criação de workspace e registro de entradas, foram priorizadas, pois são essenciais para o funcionamento básico do sistema.

### Tabela de Histórias de Usuário

| ID | Título | Valor de Negócio | Prioridade (MoSCoW) | Estimativa | Dependências |
|---|---|---|---|---|---|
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

## 3. Especificação dos Requisitos Funcionais

---

### HU-01 — Criar workspace

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** um usuário autenticado no sistema,
> **POSSO** criar um workspace de cuidado preenchendo as informações sobre o espaço e o sujeito acompanhado,
> **PARA** iniciar o acompanhamento de saúde de uma pessoa de forma centralizada, organizada e acessível a todos os membros envolvidos no cuidado.

<details>
<summary>📋 Cenário 1: Criação com sucesso</summary>

**DADO** que estou autenticado no sistema e visualizo o painel "Meus Workspaces"
E clico no botão "+ Novo Workspace" no canto superior direito
E o modal de criação é exibido com o formulário em branco
E preencho o campo "Nome do Workspace" com "Cuidados do Sr. João"
E preencho "Nome Completo do Sujeito" com "João Carlos Pereira" e a idade

**QUANDO** clico no botão "Criar Workspace"

**ENTÃO** o sistema cria o workspace com os dados informados
E me define automaticamente como administrador do workspace recém-criado
E fecha o modal e redireciona para a tela interna do workspace, exibindo o painel de registros vazio com a mensagem _"Nenhuma entrada ainda. Clique em + Nova Entrada para começar."_
E exibe uma notificação de sucesso verde no topo da tela: _"Workspace criado com sucesso!"_

</details>

<details>
<summary>📋 Cenário 2: Definição do sujeito acompanhado</summary>

**DADO** que estou no formulário de criação de workspace

**QUANDO** preencho o nome do sujeito e clico do botão em "Criar Workspace"

**ENTÃO** o sistema registra o sujeito como um participante especial do workspace, identificando-o internamente como a pessoa cujo estado de saúde será acompanhado, diferenciando-o dos demais membros
E o nome do sujeito aparece destacado no topo do painel interno do workspace com o ícone de pessoa acompanhada (ícone de coração) ao lado
E o sujeito **NÃO** recebe convite automático — ele só acessa se o administrador gerar um código de convite separadamente (conforme HU-03)

</details>

<details>
<summary>📋 Cenário 3: Dados incompletos</summary>

**DADO** que estou autenticado e abri o modal de criação de workspace
E preencho apenas o "Nome do Workspace" e deixo "Nome do Sujeito" em branco

**QUANDO** clico no botão "Criar Workspace"

**ENTÃO** o sistema impede a criação e mantém o modal aberto
E destaca os campos pendentes com borda vermelha (`#D32F2F`) e exibe abaixo de cada campo a mensagem: _"Este campo é obrigatório."_
E o foco do cursor é movido automaticamente para o primeiro campo pendente

</details>

<details>
<summary>📋 Cenário 4: Nome do Workspace já existente para o mesmo usuário</summary>

**DADO** que já possuo um workspace chamado "Cuidados do Sr. João"
E abro o modal de criação e preencho novamente o nome "Cuidados do Sr. João" com dados diferentes

**QUANDO** clico em "Criar Workspace"

**ENTÃO** o sistema permite a criação, pois workspaces com nomes iguais são permitidos desde que pertençam ao mesmo administrador
E os dois workspaces aparecem listados separadamente na tela inicial, identificados pela data de criação

</details>

<details>
<summary>📋 Cenário 5: Cancelamento da criação</summary>

**DADO** que estou com o modal de criação aberto e parcialmente preenchido

**QUANDO** clico no botão "Cancelar" ou no ícone "X" no canto superior direito do modal

**ENTÃO** o sistema fecha o modal sem salvar nenhum dado
E nenhum workspace é criado
E o painel "Meus Workspaces" permanece inalterado

</details>

> **Regras de Negócio Vinculadas:** RN-001, RN-002, RN-013

---

### HU-02 — Cadastrar e autenticar usuário

**Responsável:** Ludmila Alves

**Descrição:**

> **SENDO** uma pessoa que deseja utilizar o sistema Elo de Cuidado,
> **POSSO** me cadastrar informando meus dados pessoais e criar uma senha, e em seguida realizar login com e-mail e senha,
> **PARA** acessar o sistema de forma segura e gerenciar os workspaces dos quais faço parte.

<details>
<summary>📋 Cenário 1: Cadastro com sucesso</summary>

**DADO** que estou na tela de boas-vindas e clico em "Criar Conta"
E preencho "Nome Completo" com "Ana Paula Ferreira"
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "Senha@2026" (a barra de força exibe "Forte" em verde)
E preencho "Confirmar Senha" com "Senha@2026"

**QUANDO** clico no botão "Cadastrar"

**ENTÃO** o sistema valida os dados, cria minha conta e gera um token JWT de autenticação
E redireciona para a tela inicial exibindo a mensagem: _"Bem-vinda(o), Ana Paula! Crie seu primeiro workspace para começar."_

</details>

<details>
<summary>📋 Cenário 2: Login com sucesso</summary>

**DADO** que estou na tela de boas-vindas e clico em "Já tenho uma conta — Entrar"
E preencho "E-mail" com "ana.ferreira@email.com"
E preencho "Senha" com "Senha@2026"

**QUANDO** clico no botão "Entrar"

**ENTÃO** o sistema autentica meu acesso via token JWT e armazena o token na sessão do navegador
E redireciona para a tela inicial exibindo a lista de workspaces dos quais faço parte

</details>

<details>
<summary>📋 Cenário 3: Senha incorreta</summary>

**DADO** que estou na tela de login e preencho a senha errada

**QUANDO** clico em "Entrar"

**ENTÃO** o sistema exibe a mensagem de erro em vermelho: _"E-mail ou senha incorretos. Verifique seus dados e tente novamente."_
E o campo Senha é esvaziado automaticamente
E após **5 tentativas consecutivas com falha**, a conta é bloqueada por 15 minutos com a mensagem: _"Muitas tentativas incorretas. Tente novamente em 15 minutos."_

</details>

<details>
<summary>📋 Cenário 4: Campos obrigatórios em branco</summary>

**DADO** que deixo um ou mais campos obrigatórios sem preencher

**QUANDO** clico no botão "Cadastrar" ou "Entrar"

**ENTÃO** o sistema bloqueia o envio do formulário sem fazer requisição ao servidor
E destaca os campos vazios com borda vermelha e exibe: _"Este campo é obrigatório."_

</details>

<details>
<summary>📋 Cenário 5: Senhas não coincidem no cadastro</summary>

**ENTÃO** o sistema exibe: _"As senhas não coincidem. Por favor, verifique."_
E ambos os campos de senha são destacados com borda vermelha
E a conta não é criada

</details>

<details>
<summary>📋 Cenário 6: E-mail já cadastrado</summary>

**ENTÃO** o sistema exibe: _"Este e-mail já está em uso. Faça login ou recupere sua senha."_
E nenhuma nova conta é criada

</details>

<details>
<summary>📋 Cenário 7: Formato de e-mail inválido</summary>

**ENTÃO** o sistema exibe: _"Informe um endereço de e-mail válido."_
E o campo é destacado com borda vermelha

</details>

> **Regras de Negócio Vinculadas:** RN-013, RN-009

---

### HU-03 — Entrar por convite

**Responsável:** Anna Júlia

**Descrição:**

> **SENDO** usuário autenticado no sistema,
> **POSSO** inserir um código de convite gerado pelo administrador para ingressar em um workspace existente,
> **PARA** participar do acompanhamento colaborativo de saúde do sujeito, com acesso aos registros e ao histórico do workspace.

<details>
<summary>📋 Cenário 1: Ingresso com código válido</summary>

**DADO** que recebi o código "ELC-38XZ" do administrador

**QUANDO** preencho o campo "Código de Convite" e clico em "Confirmar"

**ENTÃO** o sistema valida o código (dentro do prazo de 24h) e me adiciona como membro
E exibe a notificação: _"Você foi adicionado ao workspace Cuidados da Vovó Rosa!"_
E o workspace aparece imediatamente na minha lista e sou redirecionado para ele

</details>

<details>
<summary>📋 Cenário 2: Código expirado (prazo de 24h vencido)</summary>

**ENTÃO** o sistema exibe em laranja: _"Este código de convite expirou. Solicite um novo código ao administrador do workspace."_

</details>

<details>
<summary>📋 Cenário 3: Código inexistente ou com erro de digitação</summary>

**ENTÃO** o sistema exibe em vermelho: _"Código inválido. Verifique se o código foi digitado corretamente e tente novamente."_

</details>

<details>
<summary>📋 Cenário 4: Usuário já é membro do workspace</summary>

**ENTÃO** o sistema exibe em azul: _"Você já é membro deste workspace."_
E meu vínculo com o workspace não é duplicado

</details>

<details>
<summary>📋 Cenário 5: Campo de código em branco</summary>

**ENTÃO** o sistema bloqueia a submissão e exibe: _"Este campo é obrigatório."_

</details>

> **Regras de Negócio Vinculadas:** RN-004, RN-005, RN-001, RN-003

---

### HU-04 — Registrar entrada no diário

**Responsável:** Ana Júlia

**Descrição:**

> **SENDO** membro de um workspace,
> **POSSO** registrar uma observação de saúde no diário do workspace, preenchendo categoria, descrição e data do ocorrido,
> **PARA** manter o histórico de saúde do sujeito acompanhado sempre atualizado, preciso e acessível.

<details>
<summary>📋 Cenário 1: Registro com sucesso</summary>

**QUANDO** preencho Categoria, Título e Descrição e clico em "Salvar Entrada"

**ENTÃO** o sistema salva o registro vinculando-o ao meu usuário como autor e registra o timestamp exato de criação
E fecha o modal e exibe: _"Entrada registrada com sucesso!"_
E o novo card aparece no topo do painel do histórico com: tag de categoria, título, autor, data/hora e os primeiros 100 caracteres da descrição com "... ver mais"

</details>

<details>
<summary>📋 Cenário 2: Campos obrigatórios não preenchidos</summary>

**ENTÃO** o sistema impede o salvamento e destaca os campos Título e Descrição com borda vermelha e exibe: _"Este campo é obrigatório."_

</details>

<details>
<summary>📋 Cenário 3: Associação automática ao autor e timestamp</summary>

**ENTÃO** o sistema registra automaticamente o usuário como autor da entrada e o timestamp do servidor
E essas informações **não podem ser editadas manualmente** por nenhum membro, garantindo a integridade e rastreabilidade do histórico

</details>

<details>
<summary>📋 Cenário 4: Seleção de categoria</summary>

**ENTÃO** o sistema persiste a entrada com a categoria selecionada
E o card no histórico exibe uma tag colorida com o nome da categoria
E o filtro de categoria em HU-08 passa a listar esta entrada ao selecionar a categoria correspondente

</details>

> **Regras de Negócio Vinculadas:** RN-013

---

### HU-05 — Solicitar exclusão de dados (LGPD)

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** usuário cadastrado no sistema,
> **POSSO** solicitar a exclusão completa e irreversível de todos os meus dados pessoais,
> **PARA** exercer meu direito à privacidade e ao esquecimento conforme a **LGPD (Lei nº 13.709/2018)**.

<details>
<summary>📋 Cenário 1: Exclusão solicitada e confirmada com sucesso</summary>

**DADO** que acesso "Minha Conta" > "Privacidade e Dados" e confirmo nas duas etapas do modal

**ENTÃO** o sistema remove todos os meus dados pessoais (nome, e-mail, senha), registros de autoria e vínculos de workspace de forma **irreversível**
E encerra minha sessão imediatamente e invalida o token JWT
E redireciona para a tela de boas-vindas com a mensagem: _"Sua conta e todos os dados associados foram removidos com sucesso. Obrigado por usar o Elo de Cuidado."_

</details>

<details>
<summary>📋 Cenário 2: Cancelamento da solicitação</summary>

**QUANDO** clico em "Cancelar" ou no ícone "X" do modal

**ENTÃO** o sistema fecha o modal sem realizar nenhuma alteração

</details>

<details>
<summary>📋 Cenário 3: Usuário é administrador de workspace ativo</summary>

**ENTÃO** o sistema interrompe o fluxo e exibe em laranja: _"Você é administrador de um ou mais workspaces com membros ativos. Transfira a administração para outro membro antes de prosseguir com a exclusão da conta."_
E a exclusão da conta permanece **bloqueada** até que a transferência seja concluída

</details>

> **Regras de Negócio Vinculadas:** RN-011, RN-012, RN-001

---

### HU-06 — Editar registro

**Responsável:** Dérick Rangel

**Descrição:**

> **SENDO** autor de um registro no diário,
> **POSSO** editar o conteúdo da minha entrada alterando os campos de categoria, título e descrição,
> **PARA** corrigir informações registradas de forma incorreta sem precisar excluir e recriar o registro.

<details>
<summary>📋 Cenário 1: Edição com sucesso</summary>

**QUANDO** clico no ícone de lápis no card, altero o conteúdo e clico em "Salvar Alterações"

**ENTÃO** o sistema substitui o conteúdo anterior pelo novo
E o card passa a exibir a tag cinza _"Editado em [data/hora]"_ abaixo do nome do autor
E a ação é registrada automaticamente no AuditLog com: nome do responsável, tipo de ação, identificação do registro e momento exato da alteração
E exibe a notificação azul: _"Registro atualizado com sucesso!"_

</details>

<details>
<summary>📋 Cenário 2: Tentativa de edição por outro membro</summary>

**ENTÃO** o ícone de lápis **não é exibido** para membros que não são autores do registro
E caso haja tentativa de acesso forçado via requisição, o sistema retorna erro **403**: _"Você não tem permissão para editar este registro."_

</details>

<details>
<summary>📋 Cenário 3: Campos obrigatórios vazios após edição</summary>

**ENTÃO** o sistema impede o salvamento e destaca o campo com borda vermelha: _"Este campo não pode ficar vazio."_

</details>

<details>
<summary>📋 Cenário 4: Cancelamento da edição</summary>

**ENTÃO** o sistema exibe o alerta: _"Deseja descartar as alterações? As modificações não salvas serão perdidas."_
E se confirmar "Descartar", o modal é fechado e o registro permanece com o conteúdo original

</details>

> **Regras de Negócio Vinculadas:** RN-008, RN-010

---

### HU-07 — Excluir registro

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** autor de uma entrada ou administrador do workspace,
> **POSSO** excluir um registro do diário mediante confirmação,
> **PARA** manter a confiabilidade e a relevância do histórico de saúde do sujeito.

<details>
<summary>📋 Cenário 1: Exclusão pelo autor com sucesso</summary>

**QUANDO** clico no ícone de lixeira e confirmo no modal

**ENTÃO** o sistema marca o registro como excluído, registrando o timestamp exato do servidor
E o card desaparece imediatamente do painel do histórico para todos os membros
E exibe: _"Registro excluído com sucesso."_

</details>

<details>
<summary>📋 Cenário 2: Exclusão pelo administrador</summary>

**ENTÃO** o sistema registra automaticamente no AuditLog: nome do responsável, identificação do registro, nome do autor original e momento exato da exclusão
E exibe: _"Registro excluído pelo administrador."_

</details>

<details>
<summary>📋 Cenário 3: Tentativa por membro sem permissão</summary>

**ENTÃO** o ícone de lixeira **não é exibido** para membros sem permissão
E caso haja tentativa de acesso forçado, o sistema retorna acesso negado: _"Você não tem permissão para excluir este registro."_

</details>

<details>
<summary>📋 Cenário 4: Cancelamento da exclusão</summary>

**ENTÃO** o sistema fecha o modal sem realizar nenhuma alteração e o registro permanece visível

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-007, RN-010

---

### HU-08 — Visualizar histórico

**Responsável:** Letícia Rodrigues

**Descrição:**

> **SENDO** membro de um workspace,
> **POSSO** visualizar o histórico completo de todas as entradas do diário, aplicando filtros por categoria e autor,
> **PARA** acompanhar a evolução do estado de saúde do sujeito ao longo do tempo.

<details>
<summary>📋 Cenário 1: Histórico com registros</summary>

**ENTÃO** o sistema carrega e exibe os cards em ordem do mais recente para o mais antigo
E o contador exibe "Exibindo X de Y registros"
E registros com status `deleted` **NÃO** aparecem na listagem

</details>

<details>
<summary>📋 Cenário 2: Histórico vazio</summary>

**ENTÃO** o sistema exibe a mensagem: _"Nenhuma entrada registrada ainda. Clique em + Nova Entrada para começar o acompanhamento."_
E o botão "+ Nova Entrada" é exibido em destaque verde

</details>

<details>
<summary>📋 Cenário 3: Filtro por categoria aplicado</summary>

**ENTÃO** o sistema recarrega a lista exibindo apenas os registros com a categoria selecionada
E o contador é atualizado corretamente

</details>

<details>
<summary>📋 Cenário 4: Filtro por autor aplicado</summary>

**ENTÃO** o sistema exibe apenas os registros criados pelo autor selecionado
E o contador é atualizado corretamente

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-013

---

### HU-09 — Gerar Relatório em PDF

**Responsável:** Maria Sabrina Pinho

**Descrição:**

> **SENDO** membro do workspace,
> **POSSO** gerar um relatório em PDF do histórico de registros, definindo período e categorias a incluir,
> **PARA** compartilhar informações de saúde do sujeito com médicos, fisioterapeutas ou familiares que não têm acesso ao sistema.

<details>
<summary>📋 Cenário 1: Geração com sucesso</summary>

**QUANDO** defino o período, categorias e clico em "Gerar e Baixar PDF"

**ENTÃO** o sistema exibe a animação de carregamento: _"Gerando relatório..."_
E em no máximo **10 segundos**, o download é iniciado automaticamente com nome no formato:
`EloDeCuidado_[NomeWorkspace]_[DataInicio]_[DataFim].pdf`

O PDF contém:
- Capa com nome do workspace, nome do sujeito e período
- Lista de registros com tag de categoria, título, autor, data/hora e descrição completa
- Rodapé com data de geração do relatório

</details>

<details>
<summary>📋 Cenário 2: Nenhum registro encontrado</summary>

**ENTÃO** o sistema exibe: _"Nenhum registro encontrado para os filtros selecionados. Ajuste o período ou as categorias e tente novamente."_
E nenhum arquivo PDF é gerado
E o painel de configuração permanece aberto para ajuste

</details>

<details>
<summary>📋 Cenário 3: Campos de período obrigatórios em branco</summary>

**ENTÃO** o sistema destaca o campo com borda vermelha e exibe: _"Informe a data de início do período."_
E nenhuma geração de PDF é iniciada

</details>

> **Regras de Negócio Vinculadas:** RN-006, RN-013

---

### HU-10 — Redefinir senha de membro

**Responsável:** Jair Ramos

**Descrição:**

> **SENDO** um administrador de workspace,
> **POSSO** redefinir a senha de qualquer membro do meu workspace,
> **PARA** recuperar o acesso ao sistema sem depender de suporte técnico externo.

<details>
<summary>📋 Cenário 1: Redefinição pelo administrador com sucesso</summary>

**QUANDO** clico em "Enviar Link" nas configurações do membro

**ENTÃO** o sistema envia um e-mail de redefinição ao membro com link temporário válido por **1 hora**
E exibe a notificação azul: _"Link de redefinição enviado para [email]."_

</details>

<details>
<summary>📋 Cenário 2: Acesso ao link de redefinição válido</summary>

**QUANDO** o membro clica no link dentro do prazo de 1 hora e define a nova senha

**ENTÃO** o sistema atualiza a senha, invalida o link e invalida todas as sessões ativas anteriores
E redireciona para a tela de login com: _"Senha atualizada com sucesso! Faça login com sua nova senha."_

</details>

<details>
<summary>📋 Cenário 3: Link de redefinição expirado</summary>

**ENTÃO** o sistema exibe: _"Este link expirou ou já foi utilizado. Por segurança, cada link de redefinição é válido por 1 hora e para um único uso."_
E exibe o botão "Solicitar Novo Link"

</details>

> **Regras de Negócio Vinculadas:** RN-009

---

### HU-11 — Registrar observações como sujeito

**Responsável:** Letícia Rodrigues

**Descrição:**

> **SENDO** sujeito acompanhado em um workspace,
> **POSSO** registrar minhas próprias observações sobre meu estado de saúde usando o mesmo formulário disponível aos demais membros,
> **PARA** contribuir ativamente com o histórico colaborativo a partir da minha perspectiva pessoal.

<details>
<summary>📋 Cenário 1: Registro com sucesso pelo sujeito</summary>

**QUANDO** o sujeito preenche e salva uma entrada

**ENTÃO** o sistema salva a entrada associada ao perfil do sujeito
E o card no histórico é exibido com **borda dourada** e a identificação **"Perspectiva do Sujeito"**, diferenciando visualmente para todos os membros
E todos os membros do workspace visualizam a entrada no histórico

</details>

<details>
<summary>📋 Cenário 2: Campos obrigatórios não preenchidos</summary>

**ENTÃO** a validação é idêntica à aplicada para os demais membros (HU-04, Cenário 2)

</details>

<details>
<summary>📋 Cenário 3: Edição e exclusão das próprias entradas pelo sujeito</summary>

**ENTÃO** o ícone de lápis e o ícone de lixeira são exibidos no card, pois o sujeito é o autor
E pode editar e excluir suas próprias entradas seguindo os mesmos fluxos de HU-06 e HU-07

</details>

> **Regras de Negócio Vinculadas:** RN-002, RN-013

---

### HU-12 — Criar workspace pessoal

**Responsável:** Ludmila Alves

**Descrição:**

> **SENDO** usuário que deseja acompanhar sua própria saúde,
> **POSSO** criar um workspace onde sou simultaneamente administrador e sujeito acompanhado,
> **PARA** registrar e organizar informações sobre meu próprio estado de saúde ao longo do tempo.

<details>
<summary>📋 Cenário 1: Criação do workspace pessoal com sucesso</summary>

**DADO** que seleciono "Para mim mesmo (Workspace Pessoal)" e o campo "Nome do Sujeito" é preenchido automaticamente com meu nome (bloqueado para edição)

**QUANDO** preencho o nome do workspace e clico em "Criar Workspace"

**ENTÃO** o sistema me define como administrador e também como sujeito acompanhado
E redireciona para a tela interna com: _"Workspace pessoal criado! Você é o administrador e o sujeito acompanhado deste espaço."_

</details>

<details>
<summary>📋 Cenário 2: Compartilhamento com outro usuário</summary>

**ENTÃO** o convidado ingressa como membro com papel padrão
E o workspace passa a funcionar de forma colaborativa sem alterar meu papel de sujeito acompanhado

</details>

<details>
<summary>📋 Cenário 3: Nome do workspace em branco</summary>

**ENTÃO** o sistema bloqueia a criação e exibe: _"Este campo é obrigatório."_
E o campo de sujeito permanece bloqueado e preenchido automaticamente

</details>

<details>
<summary>📋 Cenário 4: Visualização do workspace pessoal na lista inicial</summary>

**ENTÃO** o workspace aparece na lista com ícone especial de pessoa (indicando que sou o sujeito)
E um badge **"Workspace Pessoal"** é exibido abaixo do nome para distingui-lo dos demais

</details>

> **Regras de Negócio Vinculadas:** RN-001, RN-002, RN-003

---

## 4. Lista de Regras de Negócio

| ID | Nome | Descrição | Impacto |
|---|---|---|---|
| **RN-001** | Administrador do Workspace | Ao criar um workspace, o usuário criador assume automaticamente o papel de administrador. Cada workspace possui exatamente um administrador responsável. | HU-01, HU-03 |
| **RN-002** | Sujeito Acompanhado | Cada workspace deve possuir exatamente um sujeito acompanhado, representado por um membro com a flag `is_subject` ativa. | HU-01 |
| **RN-003** | Participação em Múltiplos Workspaces | Um usuário pode participar de vários workspaces com a mesma conta, assumindo papéis diferentes em cada um. | HU-03, HU-12 |
| **RN-004** | Acesso por Convite | O acesso a um workspace ocorre exclusivamente por convite, por meio de código gerado pelo administrador com prazo de expiração de 24 horas. | HU-03 |
| **RN-005** | Validade do Código de Convite | Códigos de convite expirados não podem ser utilizados. Um novo código deve ser gerado pelo administrador para substituí-lo. | HU-03 |
| **RN-006** | Exclusão Lógica de Registros | Registros excluídos não são removidos fisicamente do banco de dados; recebem status `deleted` e timestamp de exclusão. O conteúdo original é preservado para fins de auditoria. | HU-07, HU-08 |
| **RN-007** | Permissão de Exclusão de Registros | Apenas o autor do registro ou o administrador do workspace podem excluir entradas do diário. Outros membros não possuem essa permissão. | HU-07 |
| **RN-008** | Edição de Registros | A edição substitui o conteúdo anterior sem histórico de versões, registrando o status `edited` e o timestamp da alteração. Apenas o autor pode editar seu próprio registro. | HU-06 |
| **RN-009** | Recuperação de Senha | Apenas administradores possuem recuperação de senha por iniciativa própria. Usuários comuns têm suas senhas redefinidas pelo administrador do workspace. | HU-10 |
| **RN-010** | Registro de Auditoria | Toda ação sensível (edição e exclusão de registros e remoção de membros) deve ser registrada na tabela AuditLog com identificação do usuário responsável, entidade afetada e timestamp da ação. | HU-06, HU-07 |
| **RN-011** | Direito ao Esquecimento (LGPD) | O sistema deve permitir a exclusão completa e irreversível dos dados de um usuário mediante solicitação. A operação não pode ser desfeita. | HU-05 |
| **RN-012** | Exclusão de Workspace | Ao deletar um workspace ou quando o administrador sai sem transferir a administração, todos os dados associados são removidos permanentemente. | HU-01, HU-05 |
| **RN-013** | Autenticação Obrigatória | O acesso ao sistema e aos dados dos workspaces só pode ser realizado por usuários autenticados. Requisições sem token válido são rejeitadas. | HU-02 |

---

## 5. Lista de Requisitos Não Funcionais

### RNF-001 — Desempenho: Tempo de Resposta

- **Descrição:** O sistema deve responder às principais operações (login, criação de registro e visualização do histórico) em até 150 ms em condições normais de uso (até 100 usuários simultâneos).
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Testes via aba Network do navegador e chamadas via API (Swagger).
- **Critério de aceitação:** Pelo menos 90% das requisições devem ter tempo de resposta igual ou inferior a 150 ms.

### RNF-002 — Segurança: Controle de Acesso

- **Descrição:** O sistema deve garantir que usuários só acessem dados dos workspaces dos quais fazem parte, impedindo acessos não autorizados.
- **Classificação:** Segurança
- **Método de verificação:** Testes manuais de tentativa de acesso indevido e revisão de código dos endpoints.
- **Critério de aceitação:** Nenhum usuário consegue acessar dados de outro workspace sem permissão.

### RNF-003 — Segurança: Autenticação Obrigatória

- **Descrição:** O sistema deve exigir autenticação para acesso a qualquer funcionalidade ou dado sensível.
- **Classificação:** Segurança
- **Método de verificação:** Testes manuais tentando acessar rotas sem autenticação.
- **Critério de aceitação:** Todas as rotas protegidas retornam erro ao serem acessadas sem login.

### RNF-004 — Usabilidade: Facilidade de Uso

- **Descrição:** O sistema deve oferecer interface acessível para idosos, com botões de tamanho adequado, bom contraste de cores e navegação simplificada.
- **Classificação:** Usabilidade
- **Método de verificação:** Testes manuais com foco em acessibilidade visual e de navegação.
- **Critério de aceitação:** Todos os elementos interativos principais são acionáveis sem dificuldade e o contraste atende ao mínimo recomendado (WCAG AA).

### RNF-005 — Confiabilidade: Persistência de Dados

- **Descrição:** O sistema não deve perder registros confirmados, mesmo após reinicialização dos containers. O sistema deve realizar backups automáticos periódicos para garantir a recuperação dos dados em caso de falha.
- **Classificação:** Confiabilidade
- **Método de verificação:** Testes em ambiente Docker com reinicialização do sistema.
- **Critério de aceitação:** Todos os dados previamente salvos permanecem disponíveis após reinício. Backups são gerados automaticamente e permitem restauração dos dados.

### RNF-006 — Segurança: Auditoria de Ações

- **Descrição:** Toda ação sensível (edição, exclusão de registros e remoção de membros) deve ser registrada com usuário, ação e data/hora.
- **Classificação:** Segurança
- **Método de verificação:** Verificação direta na tabela de auditoria após execução das ações.
- **Critério de aceitação:** 100% das ações sensíveis realizadas possuem registro correspondente.

### RNF-007 — Manutenibilidade: Organização do Código

- **Descrição:** O sistema deve manter separação clara entre camadas (controller, service e repository), facilitando manutenção e evolução.
- **Classificação:** Manutenibilidade
- **Método de verificação:** Revisão de código durante pull requests.
- **Critério de aceitação:** Todas as funcionalidades seguem a separação de camadas definida.

### RNF-008 — Eficiência: Uso de Recursos

- **Descrição:** O sistema não deve apresentar vazamentos de memória durante uso contínuo de até 30 minutos.
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Monitoramento de uso de memória durante execução contínua.
- **Critério de aceitação:** Uso de memória permanece estável sem crescimento anormal.

### RNF-009 — Portabilidade: Ambiente Conteinerizado

- **Descrição:** O sistema deve ser executável em diferentes ambientes utilizando Docker.
- **Classificação:** Portabilidade
- **Método de verificação:** Execução do sistema em diferentes máquinas utilizando containers.
- **Critério de aceitação:** O sistema inicia e funciona corretamente em qualquer ambiente com Docker instalado.

### RNF-010 — Compatibilidade: Navegadores

- **Descrição:** O sistema deve funcionar corretamente nos principais navegadores modernos (Chrome, Edge e Firefox).
- **Classificação:** Compatibilidade
- **Método de verificação:** Testes manuais em diferentes navegadores.
- **Critério de aceitação:** Todas as funcionalidades principais operam sem erros nos navegadores testados.

### RNF-011 — Disponibilidade

- **Descrição:** O sistema deve estar disponível pelo menos **99,98%** do tempo.
- **Classificação:** Confiabilidade
- **Método de verificação:** Monitoramento de uptime em ambiente de produção.
- **Critério de aceitação:** Tempo de indisponibilidade não ultrapassa aproximadamente 1h45min por ano.

### RNF-012 — Escalabilidade

- **Descrição:** O sistema deve suportar entre 100 e 1.000 usuários simultâneos sem perda de desempenho.
- **Classificação:** Eficiência de desempenho
- **Método de verificação:** Testes de carga simulando 1.000 acessos simultâneos.
- **Critério de aceitação:** O sistema mantém tempo de resposta dentro do limite definido no RNF-001 com até 1.000 usuários simultâneos.

---

## 6. Declaração de Uso Ético e Responsável de Inteligência Artificial

Durante a elaboração deste documento, foram utilizadas as ferramentas **ChatGPT (OpenAI)** e **Claude (Anthropic)** como apoio na organização e melhoria da escrita. Todo o conteúdo foi revisado pelos integrantes do grupo, que são responsáveis pela veracidade das informações.

A IA foi utilizada apenas como apoio, não substituindo o trabalho do grupo, mantendo a integridade acadêmica.

---

## 7. Diagrama de MER

> ℹ️ _Consulte o documento original (PDF) para visualizar o Diagrama de MER completo._

**Entidades identificadas no diagrama:**

| Entidade | Campos principais |
|---|---|
| **User** | id (PK), email, password_hash, created_at, updated_at |
| **Workspace** | id (PK), name, created_at |
| **WorkspaceMember** | id (PK), workspace_id (FK), user_id (FK), role, is_subject, joined_at |
| **DiaryEntry** | id (PK), workspace_id (FK), author_id (FK), content, label, status, edited_at, deleted_at, created_at |
| **InviteCode** | id (PK), workspace_id (FK), code, expires_at, created_at |
| **AuditLog** | id (PK), workspace_id (FK), user_id (FK), action, entity, entity_id, timestamp |

---

## 8. Diagrama de Classe

> ℹ️ _Consulte o documento original (PDF) para visualizar o Diagrama de Classe completo._

**Classes identificadas no diagrama:**

| Classe | Atributos principais | Métodos |
|---|---|---|
| **User** | -id, -name, -email, -passwordHash, -createdAt, -updatedAt | +authenticate(), +requestDataDeletion() |
| **Workspace** | -id, -name, -createdAt | +addMember(), +removeMember(), +generateInviteCode() |
| **WorkspaceMember** | -id, -role: MemberRole, -trackedSubject: boolean, -joinedAt | +changeRole() |
| **DailyRecord** | -id, -content, -category: RecordCategory, -status: RecordStatus, -createdAt, -updatedAt, -deletedAt | +edit(), +delete() |
| **InviteCode** | -id, -code, -expiresAt, -createdAt | +validate(), +expire() |
| **AuditLog** | -id, -action, -entity, -entityId, -timestamp | +logAction() |
| **TrackedProfile** | -id, -name, -age, -basicHealthInfo | +updateProfile() |

**Enumerações:**

| Enum | Valores |
|---|---|
| `MemberRole` | ADMIN, MEMBER |
| `RecordCategory` | MEDICATION, MOOD, SYMPTOM, CONSULTATION, OBSERVATION, OTHER |
| `RecordStatus` | ACTIVE, EDITED, DELETED |

---

_Documento elaborado pelo Grupo 10 — UCB, 2026_