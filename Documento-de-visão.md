# Elo de Cuidado  
## Documento de Visão

---

## 1. Introdução

Este documento apresenta a visão geral do projeto Elo de Cuidado, uma aplicação desenvolvida para ajudar famílias a organizarem o acompanhamento da saúde de idosos. 
 
A proposta do sistema é funcionar como um diário de saúde compartilhado, no qual diferentes membros de uma família podem registrar observações importantes ao longo do tempo, como sintomas, medicamentos administrados ou acontecimentos relacionados à saúde do familiar acompanhado.

O desenvolvimento deste software surge da necessidade de melhorar a comunicação e a organização entre familiares que dividem a responsabilidade de cuidar de um idoso. Muitas vezes, essas informações ficam espalhadas em conversas, anotações ou na memória das pessoas, o que pode gerar confusão ou esquecimento.

Assim, o Elo de Cuidado busca oferecer um ambiente simples e organizado para registrar e acompanhar essas informações, facilitando o cuidado e o acompanhamento da saúde.

---

## 2. Contexto de negócio

Atualmente, muitas famílias cuidam de idosos em casa e dividem as responsabilidades entre diferentes membros. No entanto, nem sempre existe uma forma organizada de registrar informações importantes sobre a saúde da pessoa acompanhada.

É comum que anotações sobre medicamentos, sintomas ou consultas médicas sejam feitas em cadernos, aplicativos de mensagens ou até mesmo apenas lembradas pelos familiares. Isso pode gerar problemas como esquecimento de informações, dificuldade para acompanhar a evolução da saúde e falta de comunicação entre os cuidadores.

Embora existam aplicativos voltados para saúde e bem-estar, muitos deles são voltados apenas para uso individual, não permitindo um acompanhamento colaborativo entre familiares.

Diante disso, surge a necessidade de uma ferramenta que permita registrar e compartilhar informações de saúde de forma organizada entre várias pessoas, criando um histórico acessível para todos os envolvidos no cuidado.

---

## 3. Posicionamento

### 3.1 Declaração do problema

| Item | Descrição |
|------|--------|
| **O problema de** | Falta de organização e registro das informações de saúde de uma pessoa acompanhada |
| **Afeta** | Famílias, cuidadores e pessoas que precisam acompanhar a saúde de alguém |
| **Cujo impacto é** | Esquecimento de informações importantes, dificuldade de comunicação entre os familiares e falta de histórico sobre a saúde |
| **Uma solução de sucesso deveria** | Permitir registrar informações de saúde, compartilhar esses registros com familiares, manter um histórico organizado e garantir segurança e privacidade dos dados |

---

### 3.2 Declaração da visão do software

| Item | Descrição |
|------|--------|
| **Para** | Famílias, cuidadores e pessoas que desejam acompanhar ou registrar informações sobre saúde |
| **Que** | Precisam organizar e compartilhar informações importantes sobre cuidados, medicamentos e observações de saúde |
| **O** | Elo de Cuidado |
| **É um** | Sistema de diário de saúde compartilhado |
| **Que** | Permite registrar e acompanhar informações de saúde de forma organizada entre vários membros de uma família ou grupo de Cuidado |
| **Diferente de** | Aplicativos como MyTherapy, Medisafe ou Google Keep, que são focados principalmente no uso individual |
| **Nosso produto** | Oferece um espaço colaborativo onde vários familiares podem registrar informações, acompanhar o histórico de saúde e organizar o cuidado de forma conjunta |

---

## 4. Descrição das partes interessadas

| Nome | Descrição | Responsabilidades |
|-----|----------|----------------|
| **Familiar** | Membro do workspace com vínculo familiar ao sujeito acompanhado. | • Registra observações de saúde no diário do workspace.<br>• Consulta o histórico de registros para acompanhar a evolução do sujeito.<br>• Gera relatórios em PDF para apresentar a profissionais de saúde. |
| **Cuidador** | Profissional contratado que presta cuidados diretos ao idoso acompanhado. | • Registra diariamente medicamentos administrados e eventos de saúde.<br>• Mantém o histórico atualizado para acesso de familiares e médicos. |
| **Sujeito Acompanhado** | Pessoa cujo estado de saúde é monitorado no workspace. Pode ser um idoso, dependente ou o próprio usuário. | • Pode registrar suas próprias observações no workspace.<br>• Contribui com o histórico de saúde a partir da sua perspectiva.<br>• Mantém a família informada sobre seu estado de saúde. |
| **Usuário (Uso Pessoal)** | Pessoa que utiliza o sistema de forma individual para acompanhar sua própria saúde física ou mental. | • Cria conta e workspace pessoal onde é simultaneamente administrador e sujeito.<br>• Registra observações sobre seu estado físico ao longo do tempo.<br>• Pode compartilhar o workspace com profissionais de saúde ou pessoas de confiança.<br>• Pode solicitar a exclusão completa de seus dados a qualquer momento (LGPD). |
| **Profissional de Saúde** | Médico, enfermeiro ou outro profissional que acompanha o sujeito fora do sistema. | • Recebe relatórios em PDF enviados pela família e acompanha o histórico dessas informações para tomar decisões clínicas com mais segurança. Não tem acesso direto ao workspace. |

---

## 5. Visão geral do produto

### 5.1 Necessidades e funcionalidades

| Necessidade | Funcionalidade | Prioridade | Responsável |
|------------|--------------|----------|------------|
| Ter um lugar único para o cuidado, evitando que informações importantes se percam em conversas de WhatsApp ou papéis soltos. | Permitir a criação de um workspace de cuidado, que represente os familiares pelo acompanhamento de um paciente, reunindo todos os registros em um único ambiente acessível pelos membros autorizados. | Alta | Equipe de desenvolvimento |
| Permitir que diferentes pessoas envolvidas no cuidado (familiares, cuidadores, responsáveis) participem do acompanhamento da saúde do paciente. | Permitir disponibilizar convites por código com prazo de expiração de 1 hora, possibilitando que novos membros ingressem no workspace de forma controlada e segura, sem necessidade de cadastro manual pelo administrador. | Alta | Equipe de desenvolvimento |
| Organizar as informações registradas para facilitar a leitura e interpretação do histórico de saúde. | Permitir que os registros do diário possuam categorias, possibilitando identificar rapidamente o tipo de informação registrada (medicação, consulta, alimentação, etc.). | Alta | Equipe de desenvolvimento |
| Evitar que registros feitos por engano prejudiquem a confiabilidade do diário de saúde. | Permitir a exclusão de entradas do diário, realizada pelo autor ou pelo administrador do workspace, mantendo a integridade do histórico geral. | Média | Equipe de desenvolvimento |
| Facilitar a comunicação entre a família e profissionais de saúde durante consultas médicas. | Permitir a geração de relatórios em PDF a partir das anotações do dia a dia, facilitando a leitura e o compartilhamento com profissionais de saúde. | Média | Equipe de desenvolvimento |
| Garantir a privacidade dos usuários e o cumprimento das normas de proteção de dados. | Permitir que o usuário solicite a exclusão completa e definitiva de seus dados do sistema, em conformidade com a legislação de proteção de dados (LGPD). | Média | Equipe de desenvolvimento |
| Caso uma informação seja registrada de forma incorreta, como a dosagem de um medicamento, o usuário deve poder editá-la para garantir a precisão dos dados. | Permitir a edição de registros pelo próprio autor, com indicação de que o conteúdo foi alterado e registro do momento da mudança. | Média | Equipe de desenvolvimento |
| Garantir que cada espaço de cuidado tenha um responsável pela gestão das informações e dos participantes. | Permitir que ao criar um workspace, o sistema define automaticamente o usuário criador como administrador, que será responsável por gerenciar membros e convites. | Alta | Equipe de desenvolvimento |
| Permitir que usuários acessem o sistema de forma segura, garantindo autenticação por e-mail e senha. | Permitir a autenticação de usuários com e-mail e senha. | Alta | Equipe de desenvolvimento |
| Acompanhar evolução da saúde ao longo do tempo. | Permitir a visualização do histórico de registros do diário. | Média | Equipe de desenvolvimento |
| Permitir que usuários recuperem o acesso ao sistema em caso de perda de senha. | Permitir a redefinição de senha de membros pelo administrador. | Média | Equipe de desenvolvimento |
| Garantir que seja possível saber o que foi feito dentro do sistema. | Permitir o registro e rastreamento de ações relevantes no sistema, como edição e exclusão de registros e remoção de membros, garantindo a identificação do usuário responsável e o registro do momento em que cada ação foi realizada. | Média | Equipe de desenvolvimento |
| Permitir que um usuário participe de mais de um espaço de cuidado. | Permitir que um mesmo usuário esteja em vários workspaces ao mesmo tempo, podendo ter papéis diferentes em cada um. | Média | Equipe de desenvolvimento |
| Permitir o cadastro do perfil do idoso para acompanhamento da saúde dentro do sistema. | Permitir que o administrador do workspace realize o cadastro do idoso (sujeito acompanhado), informando dados como nome, idade, informações básicas de saúde. | Alta | Equipe de desenvolvimento |

---

### 5.2 Requisitos não funcionais preliminares

| Requisito não funcional | Descrição | Prioridade |
|-----------------------|----------|----------|
| **Usabilidade** | O sistema deve ser intuitivo, permitindo que idosos consigam utilizar com facilidade, incluindo opções de botões grandes, opção de aumentar fonte, cores com bom contraste e navegação simplificada. | Alta |
| **Segurança** | O sistema deve garantir que apenas usuários autorizados tenham acesso aos dados, utilizando autenticação por e-mail e senha e proteção das informações. Com criptografia de senhas, autenticação segura, controle de acesso por usuário e registro de atividades (logs). Após 5 tentativas incorretas de login, o acesso será bloqueado por 30 minutos, com o timer resetado a cada nova tentativa durante o bloqueio. | Alta |
| **Confiabilidade** | O sistema deve garantir que os registros de saúde não sejam perdidos, mesmo em caso de falhas ou reinicializações. Com implementação de backups automáticos. | Alta |
| **Desempenho** | O sistema deve carregar as páginas em até 150 milissegundos, garantindo uma experiência rápida mesmo em dispositivos simples. Com uso de cache, otimização de consultas no banco de dados e carregamento assíncrono (lazy loading). | Média |
| **Manutenibilidade** | O sistema deve ser desenvolvido de forma modular, permitindo manutenção e adição de novas funcionalidades sem impactar o funcionamento atual. Com Código modular uso de arquitetura em camadas, documentação clara e uso de boas práticas de desenvolvimento, como o código limpo. | Média |
| **Privacidade (LGPD)** | O sistema deve permitir a exclusão completa dos dados do usuário quando solicitado, atendendo à legislação de proteção de dados. Com implementação de função de exclusão completa, além de controle de consentimento do usuário. | Alta |
| **Portabilidade** | O sistema deve funcionar em diferentes navegadores (Firefox e derivados do Chromium) e dispositivos (computador, tablet e celular). | Média |
| **Disponibilidade** | O sistema deve estar disponível pelo menos 99,98% do tempo, garantindo acesso contínuo aos usuários. Com hospedagem em servidor estável, monitoramento do sistema e uso de redundância com backup de servidores. | Média |
| **Escalabilidade** | O sistema deve suportar o aumento de usuários e 100 a 1.000 usuários simultâneos registrados sem perda de desempenho. Uso de arquitetura escalável banco de dados otimizado. | Alta |

---