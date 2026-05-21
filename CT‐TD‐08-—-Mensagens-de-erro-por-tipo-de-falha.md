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
Verificar se o sistema exibe mensagens de erro específicas, claras e orientativas para diferentes tipos de falha durante o registro de entradas no diário.

### Condição Inicial

Usuário autenticado no sistema com as seguintes credenciais:

- Nome: `Carlos Silva`
- E-mail: `carlos@elodecuidado.com`

Workspace previamente cadastrado:

- Nome do workspace: `Cuidados da Vovó Rosa`
- Código de convite: `VOVO123`

Registro previamente existente no sistema:

- ID da entry: `ENT-045`
- Autor da entry: `Maria Oliveira`
- Categoria: `Medicação`
- Título: `Remédio da manhã`

O usuário `Carlos Silva` possui perfil de membro comum e não possui permissão para editar entradas criadas por outros usuários.

O modal de criação de entrada encontra-se aberto no momento da execução do teste.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Ação realizada | Clicar em "Salvar Entrada" deixando o campo "Título" vazio | Enviar requisição `POST /entries` com `"categoria": "CategoriaInvalida"` | Enviar requisição `PUT /entries/ENT-045` tentando editar entry de outro usuário | Simular indisponibilidade do backend durante salvamento |
| Campo obrigatório vazio | Sim | Não | Não | Não |
| Valor fora do formato esperado | Não | Sim | Não | Não |
| Erro de autorização | Não | Não | Sim | Não |
| Erro interno do servidor | Não | Não | Não | Sim |
| Mensagem exibida | "Este campo é obrigatório." | "Categoria inválida." | "Você não tem permissão para editar este registro." | "Erro interno do servidor. Tente novamente." |

### Casos de Teste

| Caso | Tipo de Erro | Resultado Esperado | Resultado Obtido | Estado |
|------|--------------|-------------------|------------------|--------|
| Regra 1 | Campo "Título" vazio | Sistema exibe a mensagem "Este campo é obrigatório." e impede o salvamento | A verificar | P |
| Regra 2 | Categoria inválida enviada via requisição | Sistema exibe a mensagem "Categoria inválida." e rejeita a requisição | A verificar | P |
| Regra 3 | Tentativa de edição de entry de outro usuário | Sistema exibe a mensagem "Você não tem permissão para editar este registro." | A verificar | P |
| Regra 4 | Falha interna durante salvamento | Sistema exibe a mensagem "Erro interno do servidor. Tente novamente." | A verificar | P |