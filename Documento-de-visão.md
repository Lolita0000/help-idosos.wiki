<html><head></head><body><h1>Elo de Cuidado — Documento de Visão</h1>
<blockquote>
<p>Diário de saúde compartilhado para famílias e cuidadores.</p>
</blockquote>
<hr>
<h2>Problema</h2>
<p>O acompanhamento de saúde de um idoso ou pessoa dependente de cuidados envolve múltiplos atores: familiares, cuidadores, médicos e eles frequentemente atuam de forma descoordenada. Informações sobre medicamentos, consultas, sintomas e eventos de saúde ficam dispersas entre anotações pessoais, aplicativos como whatsapp e memória individual de cada envolvido.</p>
<p>Essa fragmentação gera lacunas no histórico, retrabalho na comunicação e risco de decisões tomadas com informação incompleta.</p>
<hr>
<h2>Solução</h2>
<p>O <strong>Elo de Cuidado</strong> centraliza o registro e o acompanhamento do estado de saúde de uma pessoa de forma colaborativa, segura e rastreável. Todos os envolvidos no cuidado tem acesso ao mesmo histórico e esse histórico está disponível de forma organizada quando necessário, inclusive para compartilhamento com profissionais de saúde.</p>
<p>Além de um contexto familiar, o aplicativo serve também pra quem deseja acompanhar a própria saúde física ou mental, serve como um diário pessoal com estrutura e histórico.</p>
<hr>
<h2>Público-alvo</h2>

Segmento | Descrição
-- | --
Primário | Famílias e cuidadores de idosos
Secundário | Indivíduos em acompanhamento pessoal de saúde física ou mental

## Escopo e Decisões de Design

### Modelo de workspace

A unidade central do sistema é o **workspace**, que representa um núcleo de cuidado. Cada workspace possui exatamente um administrador, um sujeito acompanhado, e um conjunto de membros. Workspaces são completamente isolados entre si, não há compartilhamento de dados entre eles.

### Sujeito como membro

O sujeito não é uma entidade separada. Todo participante do workspace, incluindo a pessoa acompanhada, é um `WorkspaceMember` com uma flag `is_subject`. Isso permite que o próprio sujeito tenha conta, faça registros e seja administrador do seu workspace pessoal sem duplicidade de modelagem.

### Convite por código

Membros ingressam no workspace por meio de um código de convite multi-uso com prazo de expiração, gerado pelo administrador. Não há envio de convites por e-mail — decisão que simplifica a infraestrutura e elimina dependências externas.

### Registros do diário

Cada entrada possui uma label pré-definida por enum no backend — o cliente não tem acesso a CRUD de categorias. Edições substituem o conteúdo anterior sem histórico de versões, mas a entrada recebe flag de editada com timestamp. Deleções são lógicas (*soft delete*).

### Funcionalidades fora do escopo

As decisões abaixo foram tomadas conscientemente para manter o projeto entregável e coerente com a proposta central:

- Comentários em entradas de outros membros
- Edição cruzada de entradas entre membros
- Hierarquias de permissão complexas
- Ligação entre workspaces distintos

> A metáfora do "diário" define naturalmente o que entra e o que não entra no sistema, servindo de critério objetivo para avaliar novas funcionalidades propostas.

---

## Stack Tecnológica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| Frontend | React + Vite | Definido pelo grupo |
| Backend | ASP.NET (.NET 10) | Definido pelo grupo |
| Banco de dados | MariaDB | Compatibilidade com produção na AWS; elimina migração futura |
| ORM | Entity Framework | Abstração de queries, migrations gerenciadas, familiaridade do time |
| Infraestrutura | Docker + Compose | Ambiente consistente entre membros; base para deploy na AWS |
| Geração de PDF | Typst | Compilação tipográfica de alta qualidade com controle programático |

---

## Histórias de Usuário

### Workspace e Membros

**HdU1** · Familiar de um idoso  
**Quero** criar um workspace e definir meu pai como o sujeito acompanhado  
**Para** ter um espaço centralizado onde toda a família possa registrar e consultar o histórico de saúde dele.

---

**HdU2** · Administrador do workspace  
**Quero** gerar um código de convite com prazo de expiração  
**Para** permitir que outros familiares e o cuidador contratado ingressem no workspace sem que eu precise cadastrá-los manualmente.

---

**HdU3** · Administrador do workspace  
**Quero** redefinir a senha de qualquer membro que perdeu o acesso, incluindo o sujeito acompanhado  
**Para** garantir que ele volte a acompanhar o diário sem depender de fluxo externo de recuperação.

---

**HdU4** · Familiar convidado  
**Quero** ingressar no workspace usando o código enviado pelo administrador  
**Para** começar a registrar e acompanhar as observações de saúde do meu familiar sem precisar criar um workspace do zero.

### Registros do Diário

**HdU5** · Cuidador responsável pelo idoso  
**Quero** registrar no diário que o paciente tomou os medicamentos do dia e como estava seu humor  
**Para** que os familiares e o médico tenham visibilidade do estado de saúde no dia a dia, mesmo quando não estão presentes.

---

**HdU6** · Membro do workspace  
**Quero** editar uma entrada que registrei com informação incorreta sobre a dosagem de um medicamento  
**Para** garantir que o histórico reflita o que realmente aconteceu, sem que o dado errado permaneça visível.

---

**HdU7** · Administrador do workspace  
**Quero** excluir uma entrada registrada por engano por um membro  
**Para** manter o diário confiável sem remover permanentemente o dado do sistema.

### Consulta e Relatórios

**HdU8** · Familiar que mora em outra cidade  
**Quero** visualizar o histórico de registros do workspace  
**Para** acompanhar a evolução do estado de saúde do meu familiar mesmo à distância, sem precisar ligar para perguntar.

---

**HdU9** · Familiar responsável por levar o idoso ao médico  
**Quero** gerar um relatório em PDF com os registros do último mês  
**Para** apresentar ao médico um histórico detalhado das observações feitas pela família e pelo cuidador.

### Uso Pessoal

**HdU10** · Idoso que acompanha a própria saúde  
**Quero** registrar minhas próprias observações no workspace  
**Para** contribuir com meu histórico de cuidado e manter minha família informada sobre como me sinto.

---

**HdU11** · Pessoa que quer acompanhar a própria saúde mental  
**Quero** criar uma conta e um workspace pessoal onde sou o sujeito  
**Para** ter um diário estruturado e com histórico onde posso registrar meu estado emocional ao longo do tempo.

### Dados e Privacidade

**HdU12** · Usuário do sistema  
**Quero** solicitar a exclusão completa dos meus dados  
**Para** ter a garantia de que nenhuma informação minha permanece armazenada após encerrar o uso da aplicação.

---

## Objetivos Específicos

| ID | Objetivo |
|---|---|
| OE1 | Permitir o cadastro e autenticação de usuários no sistema por meio de e-mail e senha. |
| OE2 | Permitir a criação de workspaces que representem núcleos de cuidado vinculados a um sujeito acompanhado. |
| OE3 | Permitir o ingresso de novos membros em um workspace por meio de código de convite com prazo de expiração. |
| OE4 | Permitir o registro de observações de saúde no formato de diário, com categorização por label. |
| OE5 | Permitir a edição de registros existentes, registrando a data e hora da alteração. |
| OE6 | Permitir a exclusão lógica de registros, mantendo os dados no banco com status de exclusão e data. |
| OE7 | Permitir a geração de relatório em PDF consolidando os registros de saúde de um workspace. |
| OE8 | Garantir o controle de acesso por perfil, diferenciando as permissões de administrador e membro. |
| OE9 | Garantir a rastreabilidade de ações sensíveis realizadas no sistema por meio de log de auditoria. |
| OE10 | Garantir mecanismos de exclusão completa de dados de um usuário em conformidade com a LGPD. |<html><head></head><body><h1>Elo de Cuidado — Documento de Visão</h1>
<blockquote>
<p>Diário de saúde compartilhado para famílias e cuidadores.</p>
</blockquote>
<hr>
<h2>Sumário</h2>
<ul>
<li><a href="https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#problema">Problema</a></li>
<li><a href="https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#solu%C3%A7%C3%A3o">Solução</a></li>
<li><a href="https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#p%C3%BAblico-alvo">Público-alvo</a></li>
<li><a href="https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#escopo-e-decis%C3%B5es-de-design">Escopo e Decisões de Design</a></li>
<li><a href="https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#stack-tecnol%C3%B3gica">Stack Tecnológica</a></li>
<li><a href="https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#hist%C3%B3rias-de-usu%C3%A1rio">Histórias de Usuário</a></li>
<li><a href="https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#objetivos-espec%C3%ADficos">Objetivos Específicos</a></li>
</ul>
<hr>
<h2>Problema</h2>
<p>O acompanhamento de saúde de um idoso ou pessoa dependente de cuidados envolve múltiplos atores — familiares, cuidadores, médicos — que frequentemente atuam de forma descoordenada. Informações sobre medicamentos, consultas, sintomas e eventos de saúde ficam dispersas entre anotações pessoais, conversas de aplicativos de mensagens e memória individual de cada envolvido.</p>
<p>Essa fragmentação gera lacunas no histórico, retrabalho na comunicação e risco de decisões tomadas com informação incompleta.</p>
<hr>
<h2>Solução</h2>
<p>O <strong>Elo de Cuidado</strong> centraliza o registro e o acompanhamento contínuo do estado de saúde de uma pessoa em um ambiente colaborativo, seguro e rastreável — garantindo que todos os envolvidos no cuidado tenham acesso ao mesmo histórico e que esse histórico esteja disponível de forma organizada quando necessário, inclusive para compartilhamento com profissionais de saúde.</p>
<p>Além do contexto familiar, o aplicativo serve igualmente para quem deseja acompanhar a própria saúde física ou mental — um diário pessoal com estrutura e histórico persistente.</p>
<hr>
<h2>Público-alvo</h2>

Segmento | Descrição
-- | --
Primário | Famílias e cuidadores de idosos
Secundário | Indivíduos em acompanhamento pessoal de saúde física ou mental

</body></html># Elo de Cuidado — Documento de Visão

> Diário de saúde compartilhado para famílias e cuidadores.

---

## Sumário

- [[Problema](https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#problema)](#problema)
- [[Solução](https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#solu%C3%A7%C3%A3o)](#solução)
- [[Público-alvo](https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#p%C3%BAblico-alvo)](#público-alvo)
- [[Escopo e Decisões de Design](https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#escopo-e-decis%C3%B5es-de-design)](#escopo-e-decisões-de-design)
- [[Stack Tecnológica](https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#stack-tecnol%C3%B3gica)](#stack-tecnológica)
- [[Histórias de Usuário](https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#hist%C3%B3rias-de-usu%C3%A1rio)](#histórias-de-usuário)
- [[Objetivos Específicos](https://claude.ai/chat/07c22178-d67d-4b5e-b283-b2c4b53b61b1#objetivos-espec%C3%ADficos)](#objetivos-específicos)

---

## Problema

O acompanhamento de saúde de um idoso ou pessoa dependente de cuidados envolve múltiplos atores — familiares, cuidadores, médicos — que frequentemente atuam de forma descoordenada. Informações sobre medicamentos, consultas, sintomas e eventos de saúde ficam dispersas entre anotações pessoais, conversas de aplicativos de mensagens e memória individual de cada envolvido.

Essa fragmentação gera lacunas no histórico, retrabalho na comunicação e risco de decisões tomadas com informação incompleta.

---

## Solução

O **Elo de Cuidado** centraliza o registro e o acompanhamento contínuo do estado de saúde de uma pessoa em um ambiente colaborativo, seguro e rastreável — garantindo que todos os envolvidos no cuidado tenham acesso ao mesmo histórico e que esse histórico esteja disponível de forma organizada quando necessário, inclusive para compartilhamento com profissionais de saúde.

Além do contexto familiar, o aplicativo serve igualmente para quem deseja acompanhar a própria saúde física ou mental — um diário pessoal com estrutura e histórico persistente.

---

## Público-alvo

| Segmento | Descrição |
|---|---|
| Primário | Famílias e cuidadores de idosos |
| Secundário | Indivíduos em acompanhamento pessoal de saúde física ou mental |

---

## Escopo e Decisões de Design

### Modelo de workspace

A unidade central do sistema é o **workspace**, que representa um núcleo de cuidado. Cada workspace possui exatamente um administrador, um sujeito acompanhado, e um conjunto de membros. Workspaces são completamente isolados entre si — não há compartilhamento de dados entre eles.

### Sujeito como membro

O sujeito não é uma entidade separada. Todo participante do workspace — incluindo a pessoa acompanhada — é um `WorkspaceMember` com uma flag `is_subject`. Isso permite que o próprio sujeito tenha conta, faça registros e seja administrador do seu workspace pessoal sem duplicidade de modelagem.

### Convite por código

Membros ingressam no workspace por meio de um código de convite multi-uso com prazo de expiração, gerado pelo administrador. Não há envio de convites por e-mail — decisão que simplifica a infraestrutura e elimina dependências externas.

### Registros do diário

Cada entrada possui uma label pré-definida por enum no backend — o cliente não tem acesso a CRUD de categorias. Edições substituem o conteúdo anterior sem histórico de versões, mas a entrada recebe flag de editada com timestamp. Deleções são lógicas (*soft delete*).

### Funcionalidades fora do escopo

As decisões abaixo foram tomadas conscientemente para manter o projeto entregável e coerente com a proposta central:

- Comentários em entradas de outros membros
- Edição cruzada de entradas entre membros
- Hierarquias de permissão complexas
- Ligação entre workspaces distintos

> A metáfora do "diário" define naturalmente o que entra e o que não entra no sistema, servindo de critério objetivo para avaliar novas funcionalidades propostas.

---

## Stack Tecnológica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| Frontend | React + Vite | Definido pelo grupo |
| Backend | ASP.NET (.NET 10) | Definido pelo grupo |
| Banco de dados | MariaDB | Compatibilidade com produção na AWS; elimina migração futura |
| ORM | Entity Framework | Abstração de queries, migrations gerenciadas, familiaridade do time |
| Infraestrutura | Docker + Compose | Ambiente consistente entre membros; base para deploy na AWS |
| Geração de PDF | Typst | Compilação tipográfica de alta qualidade com controle programático |

---

## Histórias de Usuário

### Workspace e Membros

**HdU1** · Familiar de um idoso  
**Quero** criar um workspace e definir meu pai como o sujeito acompanhado  
**Para** ter um espaço centralizado onde toda a família possa registrar e consultar o histórico de saúde dele.

---

**HdU2** · Administrador do workspace  
**Quero** gerar um código de convite com prazo de expiração  
**Para** permitir que outros familiares e o cuidador contratado ingressem no workspace sem que eu precise cadastrá-los manualmente.

---

**HdU3** · Administrador do workspace  
**Quero** redefinir a senha de qualquer membro que perdeu o acesso, incluindo o sujeito acompanhado  
**Para** garantir que ele volte a acompanhar o diário sem depender de fluxo externo de recuperação.

---

**HdU4** · Familiar convidado  
**Quero** ingressar no workspace usando o código enviado pelo administrador  
**Para** começar a registrar e acompanhar as observações de saúde do meu familiar sem precisar criar um workspace do zero.

### Registros do Diário

**HdU5** · Cuidador responsável pelo idoso  
**Quero** registrar no diário que o paciente tomou os medicamentos do dia e como estava seu humor  
**Para** que os familiares e o médico tenham visibilidade do estado de saúde no dia a dia, mesmo quando não estão presentes.

---

**HdU6** · Membro do workspace  
**Quero** editar uma entrada que registrei com informação incorreta sobre a dosagem de um medicamento  
**Para** garantir que o histórico reflita o que realmente aconteceu, sem que o dado errado permaneça visível.

---

**HdU7** · Administrador do workspace  
**Quero** excluir uma entrada registrada por engano por um membro  
**Para** manter o diário confiável sem remover permanentemente o dado do sistema.

### Consulta e Relatórios

**HdU8** · Familiar que mora em outra cidade  
**Quero** visualizar o histórico de registros do workspace  
**Para** acompanhar a evolução do estado de saúde do meu familiar mesmo à distância, sem precisar ligar para perguntar.

---

**HdU9** · Familiar responsável por levar o idoso ao médico  
**Quero** gerar um relatório em PDF com os registros do último mês  
**Para** apresentar ao médico um histórico detalhado das observações feitas pela família e pelo cuidador.

### Uso Pessoal

**HdU10** · Idoso que acompanha a própria saúde  
**Quero** registrar minhas próprias observações no workspace  
**Para** contribuir com meu histórico de cuidado e manter minha família informada sobre como me sinto.

---

**HdU11** · Pessoa que quer acompanhar a própria saúde mental  
**Quero** criar uma conta e um workspace pessoal onde sou o sujeito  
**Para** ter um diário estruturado e com histórico onde posso registrar meu estado emocional ao longo do tempo.

### Dados e Privacidade

**HdU12** · Usuário do sistema  
**Quero** solicitar a exclusão completa dos meus dados  
**Para** ter a garantia de que nenhuma informação minha permanece armazenada após encerrar o uso da aplicação.

---

## Objetivos Específicos

| ID | Objetivo |
|---|---|
| OE1 | Permitir o cadastro e autenticação de usuários no sistema por meio de e-mail e senha. |
| OE2 | Permitir a criação de workspaces que representem núcleos de cuidado vinculados a um sujeito acompanhado. |
| OE3 | Permitir o ingresso de novos membros em um workspace por meio de código de convite com prazo de expiração. |
| OE4 | Permitir o registro de observações de saúde no formato de diário, com categorização por label. |
| OE5 | Permitir a edição de registros existentes, registrando a data e hora da alteração. |
| OE6 | Permitir a exclusão lógica de registros, mantendo os dados no banco com status de exclusão e data. |
| OE7 | Permitir a geração de relatório em PDF consolidando os registros de saúde de um workspace. |
| OE8 | Garantir o controle de acesso por perfil, diferenciando as permissões de administrador e membro. |
| OE9 | Garantir a rastreabilidade de ações sensíveis realizadas no sistema por meio de log de auditoria. |
| OE10 | Garantir mecanismos de exclusão completa de dados de um usuário em conformidade com a LGPD. |