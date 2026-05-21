**Responsável:** Jair Ramos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-11 |
| Título | Combinações de campos na criação de workspace |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T2 - Criar workspace sem sujeito |
| Requisito | R1 - HU-01 Criar workspace |
| Modo de Falha | F26 - Workspace sem sujeito acompanhado |
| Responsável | Jair Ramos Santos |
| Estado | P - Pendente |

### Objetivo
Verificar o comportamento do sistema para todas as combinações de preenchimento dos campos obrigatórios na criação do workspace.

### Condição Inicial
Usuário autenticado na tela de criação de workspace com o modal aberto e os campos em branco.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Nome do workspace | "Cuidados do Sr. João" | "Cuidados do Sr. João" | (em branco) | (em branco) |
| Nome do sujeito | "João Carlos Pereira" | (em branco) | "João Carlos Pereira" | (em branco) |
| Workspace criado | Sim | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim — campo sujeito destacado | Sim — campo nome destacado | Sim — ambos os campos destacados |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos preenchidos | Workspace criado com sucesso | A verificar | P |
| Regra 2 | Nome preenchido, sujeito em branco | Erro no campo sujeito | A verificar | P |
| Regra 3 | Sujeito preenchido, nome em branco | Erro no campo nome | A verificar | P |
| Regra 4 | Todos os campos em branco | Erros em todos os campos obrigatórios | A verificar | P |