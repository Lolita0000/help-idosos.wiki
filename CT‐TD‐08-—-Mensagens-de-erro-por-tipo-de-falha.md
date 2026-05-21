**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-08 |
| Título | Mensagens de erro por tipo de falha |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF19 - Mensagens de erro ao usuário |
| Requisito | R4 - HU-04 Registrar entrada no diário |
| Modo de Falha | F19 - Mensagens de erro genéricas |
| Responsável | Ana Luiza Rodrigues Machado |
| Estado | P - Pendente |

### Objetivo
Verificar se o sistema exibe mensagens de erro específicas e orientativas para cada tipo de falha.

### Condição Inicial
Usuário autenticado no sistema acessando o modal de nova entrada no workspace "Cuidados da Vovó Rosa". Cada regra simula um tipo diferente de falha durante a tentativa de salvar uma entrada.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Ação realizada | Clicar em "Salvar Entrada" com campo "Título" em branco | Inserir "CategoriaInvalida" no campo categoria via requisição direta | Tentar editar registro de outro membro via requisição direta | Simular queda do servidor durante salvamento |
| Campo obrigatório vazio | Sim | Não | Não | Não |
| Valor fora do formato | Não | Sim | Não | Não |
| Erro de autorização | Não | Não | Sim | Não |
| Erro de servidor | Não | Não | Não | Sim |
| Mensagem exibida | "Este campo é obrigatório." | "Categoria inválida." | "Você não tem permissão para editar este registro." | "Erro interno do servidor. Tente novamente." |

### Casos de Teste

| Caso | Tipo de Erro | Resultado Esperado | Resultado Obtido | Estado |
|------|-------------|-------------------|------------------|--------|
| Regra 1 | Campo "Título" vazio | Mensagem "Este campo é obrigatório." | A verificar | P |
| Regra 2 | Categoria inválida via requisição | Mensagem "Categoria inválida." | A verificar | P |
| Regra 3 | Edição de registro alheio via requisição | Mensagem "Você não tem permissão para editar este registro." | A verificar | P |
| Regra 4 | Erro de servidor durante salvamento | Mensagem "Erro interno do servidor. Tente novamente." | A verificar | P |