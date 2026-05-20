# Requisitos Funcionais

---

##  ALTA PRIORIDADE

### RF01 - Autenticação de Usuário
**Descrição:** O sistema deve permitir a autenticação de usuários por e-mail e senha.   
**Classificação:** Funcional  
**Referência:** RdN: RN-003 | HdU: HU-02  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário possui cadastro válido  
QUANDO informa e-mail e senha corretos  
ENTÃO o sistema permite o acesso ao sistema  

---

### RF02 - Criação de Workspace
**Descrição:** O sistema deve permitir a criação de um workspace de cuidado.  
**Classificação:** Funcional  
**Referência:** RdN: RN-001, RN-002 | HdU: HU-01  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário está autenticado  
QUANDO cria um novo workspace  
ENTÃO o sistema cria o workspace  
E define o usuário como administrador  

---

### RF03 - Entrada por Convite
**Descrição:** O sistema deve permitir que usuários ingressem em um workspace por código de convite.  
**Classificação:** Funcional  
**Referência:** RdN: RN-003 | HdU: HU-03  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário está autenticado  
E possui um código válido  
QUANDO informa o código  
ENTÃO o sistema adiciona o usuário ao workspace  

---

### RF04 - Registro no Diário
**Descrição:** O sistema deve permitir o registro de observações no diário de saúde.  
**Classificação:** Funcional  
**Referência:** RdN: RN-004 (integridade dos dados) | HdU: HU-04  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário está autenticado  
E pertence a um workspace  
QUANDO registra uma observação  
ENTÃO o sistema salva o registro  
E associa ao usuário  

---

### RF05 - Edição de Registro
**Descrição:** O sistema deve permitir a edição de registros pelo autor.  
**Classificação:** Funcional  
**Referência:** RdN: RN-004 | HdU: HU-06  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário é autor do registro  
QUANDO edita o conteúdo  
ENTÃO o sistema atualiza o registro  
E marca como editado  

---

##  MÉDIA PRIORIDADE

### RF06 - Exclusão de Registro
**Descrição:** O sistema deve permitir a exclusão de registros pelo autor ou administrador.  
**Classificação:** Funcional  
**Referência:** RdN: RN-001 | HdU: HU-07  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário é autor ou administrador  
QUANDO solicita exclusão  
ENTÃO o sistema marca o registro como excluído  

---

### RF07 - Visualização do Histórico
**Descrição:** O sistema deve permitir visualizar o histórico de registros.  
**Classificação:** Funcional  
**Referência:** RdN: RN-003 | HdU: HU-08  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário pertence ao workspace  
QUANDO acessa o histórico  
ENTÃO o sistema exibe os registros  

---

### RF08 - Geração de Relatório em PDF
**Descrição:** O sistema deve permitir gerar relatórios em PDF.  
**Classificação:** Funcional  
**Referência:** RdN: RN-004 | HdU: HU-09  

**Critério de Aceitação (Gherkin):**  
DADO que existem registros no sistema  
QUANDO o usuário solicita o relatório  
ENTÃO o sistema gera um arquivo PDF  

---

### RF09 - Redefinição de Senha
**Descrição:** O sistema deve permitir redefinição de senha por administrador.  
**Classificação:** Funcional  
**Referência:** RdN: RN-001 | HdU: HU-10  

**Critério de Aceitação (Gherkin):**  
DADO que o administrador seleciona um usuário  
QUANDO redefine a senha  
ENTÃO o sistema atualiza a senha  

---

### RF10 - Exclusão de Dados (LGPD)
**Descrição:** O sistema deve permitir a exclusão completa dos dados do usuário.  
**Classificação:** Funcional  
**Referência:** RdN: LGPD | HdU: HU-05  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário está autenticado e deseja excluir sua conta permanentemente
QUANDO confirma a ação  
ENTÃO o sistema remove todos os dados  

---

##  BAIXA PRIORIDADE

### RF11 - Registro de Auditoria
**Descrição:** O sistema deve registrar ações importantes realizadas.  
**Classificação:** Funcional  
**Referência:** RdN: AuditLog | HdU: HU-11  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário está autenticado e realiza uma ação sensível no sistema

QUANDO ocorre edição ou exclusão  
ENTÃO o sistema registra usuário, ação e data  

---

### RF12 - Workspace Pessoal
**Descrição:** O sistema deve permitir criação de workspace individual.  
**Classificação:** Funcional  
**Referência:** RdN: RN-003 | HdU: HU-12  

**Critério de Aceitação (Gherkin):**  
DADO que o usuário deseja uso individual  
QUANDO cria workspace pessoal  
ENTÃO o sistema cria ambiente exclusivo  