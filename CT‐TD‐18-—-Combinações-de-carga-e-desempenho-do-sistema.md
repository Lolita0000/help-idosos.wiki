**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-18 |
| Título | Combinações de carga e desempenho do sistema |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF43 - Carga com 1000 usuários simultâneos |
| Requisito | R4 - HU-04 Registrar entrada no diário |
| Modo de Falha | F43 - Escalabilidade insuficiente |
| Responsável | Maria Sabrina Pinho dos Santos |
| Estado | P - Pendente |

### Objetivo
Verificar o comportamento do sistema sob diferentes níveis de carga simultânea de usuários e identificar o ponto de degradação de desempenho.

### Condição Inicial
Sistema executando em ambiente Dockerizado local com banco de dados populado com dados de teste. Os testes de carga são simulados via ferramenta k6 ou JMeter, executando requisições simultâneas ao endpoint `POST /entries` com os seguintes dados:
- Workspace: "Cuidados da Vovó Rosa"
- Categoria: "Medicação"
- Título: "Administração de insulina"
- Descrição: "Aplicado 10 UI de insulina às 08h00"

O limite aceitável de tempo de resposta é de 150ms conforme definido no RNF-001.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuários simultâneos | 100 usuários | 1000 usuários | 1001 usuários ou mais |
| Usuários simultâneos até 100 | Sim | Não | Não |
| Usuários simultâneos até 1000 | Não | Sim | Não |
| Usuários simultâneos acima de 1000 | Não | Não | Sim |
| Tempo de resposta dentro de 150ms | Sim | Sim | Não |
| Degradação de desempenho | Não | Não | Sim |

### Casos de Teste

| Caso | Usuários | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|-------------------|------------------|--------|
| Regra 1 | 100 usuários simultâneos | Tempo de resposta dentro de 150ms | A verificar | P |
| Regra 2 | 1000 usuários simultâneos | Tempo de resposta dentro de 150ms | A verificar | P |
| Regra 3 | 1001 usuários simultâneos ou mais | Degradação de desempenho identificada | A verificar | P |