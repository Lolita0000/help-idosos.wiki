## Personas / Perfis de Usuários

Antes de apresentar as histórias de usuário, é importante definir os perfis que interagem com o sistema:

**Administrador do Workspace**  
Responsável por gerenciar o workspace. Pode convidar membros, redefinir senhas, excluir registros e garantir o bom funcionamento do ambiente.

**Familiar de um idoso**  
Pessoa da família que acompanha a saúde do idoso. Pode visualizar registros e também contribuir com informações no diário.

**Familiar convidado**  
Familiar que foi adicionado ao workspace por meio de um convite. Possui acesso para registrar e consultar informações.

**Cuidador**  
Profissional responsável pelo cuidado direto do idoso. Registra informações diárias como medicação, humor e observações gerais. 

**Membro do Workspace**  
Usuário genérico com acesso ao workspace. Pode registrar e editar informações no diário.

**Familiar que mora em outra cidade**  
Usuário que depende do sistema para acompanhar remotamente a saúde do familiar.

**Familiar responsável por consultas médicas**  
Responsável por levar o idoso ao médico e utilizar os relatórios do sistema para acompanhamento clínico.

**Idoso (sujeito acompanhado)**  
Pessoa cuja saúde está sendo monitorada no sistema. Pode, opcionalmente, registrar suas próprias observações.

**Usuário individual (uso pessoal)**  
Pessoa que utiliza o sistema para acompanhar sua própria saúde (física ou mental), sem envolver outros membros.

**Usuário do sistema**  
Qualquer pessoa que utiliza a aplicação e possui direitos sobre seus dados (ex: exclusão de conta).

## Histórias de Usuário

## Workspace e Membros

**HdU1** · Familiar de um idoso<br>
**Quero** criar um workspace e definir meu pai como o sujeito acompanhado<br>
**Para** ter um espaço centralizado onde toda a família possa registrar e consultar o histórico de saúde dele.

---

**HdU2** · Administrador do workspace<br>
**Quero** gerar um código de convite com prazo de expiração<br>
**Para** permitir que outros familiares e o cuidador contratado ingressem no workspace sem que eu precise cadastrá-los manualmente.

---

**HdU3** · Administrador do workspace<br>
**Quero** redefinir a senha de um membro que perdeu o acesso<br>
**Para** garantir que ele volte a acompanhar o diário sem depender de fluxo externo de recuperação.

---

**HdU4** · Familiar convidado<br>
**Quero** ingressar no workspace usando o código enviado pelo administrador<br>
**Para** começar a registrar e acompanhar as observações de saúde do meu familiar sem precisar criar um workspace do zero.

## Registros do Diário

**HdU5** · Cuidador responsável pelo idoso<br>
**Quero** registrar no diário que o paciente tomou os medicamentos do dia e como estava seu humor<br>
**Para** que os familiares e o médico tenham visibilidade do estado de saúde no dia a dia, mesmo quando não estão presentes.

---

**HdU6** · Membro do workspace<br>
**Quero** editar uma entrada que registrei com informação incorreta sobre a dosagem de um medicamento<br>
**Para** garantir que o histórico reflita o que realmente aconteceu, sem que o dado errado permaneça visível.

---

**HdU7** · Administrador do workspace<br>
**Quero** excluir uma entrada registrada por engano por um membro<br>
**Para** manter o diário confiável sem remover permanentemente o dado do sistema.

## Consulta e Relatórios

**HdU8** · Familiar que mora em outra cidade<br>
**Quero** visualizar o histórico de registros do workspace<br>
**Para** acompanhar a evolução do estado de saúde do meu familiar mesmo à distância, sem precisar ligar para perguntar.

---

**HdU9** · Familiar responsável por levar o idoso ao médico<br>
**Quero** gerar um relatório em PDF com os registros do último mês<br>
**Para** apresentar ao médico um histórico detalhado das observações feitas pela família e pelo cuidador.

## Uso Pessoal

**HdU10** · Idoso que acompanha a própria saúde<br>
**Quero** registrar minhas próprias observações no workspace<br>
**Para** contribuir com meu histórico de cuidado e manter minha família informada sobre como me sinto.

---

**HdU11** · Pessoa que quer acompanhar a própria saúde mental<br>
**Quero** criar uma conta e um workspace pessoal onde sou o sujeito<br>
**Para** ter um diário estruturado e com histórico onde posso registrar meu estado emocional ao longo do tempo.

## Dados e Privacidade

**HdU12** · Usuário do sistema<br>
**Quero** solicitar a exclusão completa dos meus dados<br>
**Para** ter a garantia de que nenhuma informação minha permanece armazenada após encerrar o uso da aplicação.