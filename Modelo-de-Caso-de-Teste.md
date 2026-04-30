# Modelo de Caso de Teste

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026

---

## 1. Introdução

Esta página define o template padrão e as instruções para criação de casos de teste do sistema Elo de Cuidado. Todos os casos de teste documentados na wiki devem seguir este modelo. 

As técnicas de teste de caixa preta utilizadas são:

| Técnica | Descrição |
|---------|-----------|
| Partição de Equivalência (PE) | Divide os dados de entrada em classes válidas e inválidas, testando um valor representativo de cada classe |
| Análise de Valor de Borda (AVB) | Testa os valores nos limites das partições de equivalência, onde os erros tendem a ocorrer com mais frequência |
| Tabela de Decisão (TD) | Mapeia combinações de condições de entrada e as ações esperadas do sistema para cada combinação |

---

## 2. Template do Caso de Teste

### Identificação

| Campo | Descrição |
|-------|-----------|
| ID do Caso de Teste | Identificador único (ex: CT-PE-01, CT-AVB-01, CT-TD-01) |
| Título | Nome descritivo do caso de teste |
| Técnica | Partição de Equivalência, Análise de Valor de Borda ou Tabela de Decisão |
| Tipo | Teste de Aceite (T) ou Teste de Controle de Falha (TF) |
| Referência | Código do teste de aceite ou controle relacionado (ex: T6, TF1) |
| Requisito | Requisito funcional relacionado (ex: R2 — HU-02) |
| Modo de Falha | Modo de falha relacionado se aplicável (ex: F1 — Token JWT) |
| Responsável | Nome do integrante responsável |
| Data | Data de criação do caso de teste |
| Estado | Pendente, Em construção, Implementado, Aprovado ou Reprovado |

---

### Descrição

| Campo | Descrição |
|-------|-----------|
| Objetivo | Descrever o que o caso de teste pretende verificar |
| Preconditions | Condições que devem ser satisfeitas antes da execução do teste |
| Dados de Entrada | Valores ou ações fornecidos ao sistema durante o teste |
| Resultado Esperado | Comportamento esperado do sistema após a execução |
| Resultado Obtido | Comportamento real observado durante a execução (preenchido após execução) |
| Evidência | Link para print ou log de execução (preenchido após execução) |

---

### Partições de Equivalência (quando aplicável)

| Classe | Tipo | Valores de Exemplo | Válida |
|--------|------|-------------------|--------|
| Classe 1 | Válida | Exemplo de valor válido | Sim |
| Classe 2 | Inválida | Exemplo de valor inválido | Não |

---

### Valores de Borda (quando aplicável)

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Mínimo válido | Valor no limite inferior válido | Sistema aceita |
| Abaixo do mínimo | Valor abaixo do limite inferior | Sistema rejeita |
| Máximo válido | Valor no limite superior válido | Sistema aceita |
| Acima do máximo | Valor acima do limite superior | Sistema rejeita |

---

### Tabela de Decisão (quando aplicável)

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Condição 1 | V | V | F | F |
| Condição 2 | V | F | V | F |
| Ação esperada | Ação A | Ação B | Ação C | Ação D |

---

## 3. Instruções de Preenchimento

### Como identificar o ID

Os IDs dos casos de teste seguem o padrão:

| Formato | Significado |
|---------|-------------|
| CT-PE-XX | Caso de teste usando Partição de Equivalência |
| CT-AVB-XX | Caso de teste usando Análise de Valor de Borda |
| CT-TD-XX | Caso de teste usando Tabela de Decisão |

Onde XX é o número sequencial do caso de teste.

### Como escolher a técnica

| Situação | Técnica Recomendada |
|----------|-------------------|
| Campo com faixas de valores válidos e inválidos | Partição de Equivalência |
| Campo com limites numéricos ou de tamanho | Análise de Valor de Borda |
| Funcionalidade com múltiplas condições combinadas | Tabela de Decisão |

### Como definir o estado

| Estado | Quando usar |
|--------|-------------|
| P — Pendente | Caso de teste criado mas ainda não implementado |
| C — Em construção | Caso de teste sendo implementado |
| I — Implementado | Caso de teste implementado e pronto para execução |
| A — Aprovado | Caso de teste executado e resultado esperado confirmado |
| R — Reprovado | Caso de teste executado e resultado divergiu do esperado |

---

## 4. Referências

- CARPINETTI, Luiz Cesar Ribeiro. Gestão da qualidade. São Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Lígia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.