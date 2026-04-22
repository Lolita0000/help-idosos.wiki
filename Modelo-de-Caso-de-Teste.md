# Modelo de Caso de Teste

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026

---

## 1. Introducao

Esta pagina define o template padrao e as instrucoes para criacao de casos de teste do sistema Elo de Cuidado. Todos os casos de teste documentados na wiki devem seguir este modelo.

As tecnicas de teste de caixa preta utilizadas sao:

| Tecnica | Descricao |
|---------|-----------|
| Particao de Equivalencia (PE) | Divide os dados de entrada em classes validas e invalidas, testando um valor representativo de cada classe |
| Analise de Valor de Borda (AVB) | Testa os valores nos limites das particoes de equivalencia, onde os erros tendem a ocorrer com mais frequencia |
| Tabela de Decisao (TD) | Mapeia combinacoes de condicoes de entrada e as acoes esperadas do sistema para cada combinacao |

---

## 2. Template do Caso de Teste

### Identificacao

| Campo | Descricao |
|-------|-----------|
| ID do Caso de Teste | Identificador unico (ex: CT-PE-01, CT-AVB-01, CT-TD-01) |
| Titulo | Nome descritivo do caso de teste |
| Tecnica | Particao de Equivalencia, Analise de Valor de Borda ou Tabela de Decisao |
| Tipo | Teste de Aceite (T) ou Teste de Controle de Falha (TF) |
| Referencia | Codigo do teste de aceite ou controle relacionado (ex: T6, TF1) |
| Requisito | Requisito funcional relacionado (ex: R2 — HU-02) |
| Modo de Falha | Modo de falha relacionado se aplicavel (ex: F1 — Token JWT) |
| Responsavel | Nome do integrante responsavel |
| Data | Data de criacao do caso de teste |
| Estado | Pendente, Em construcao, Implementado, Aprovado ou Reprovado |

---

### Descricao

| Campo | Descricao |
|-------|-----------|
| Objetivo | Descrever o que o caso de teste pretende verificar |
| Preconditions | Condicoes que devem ser satisfeitas antes da execucao do teste |
| Dados de Entrada | Valores ou acoes fornecidos ao sistema durante o teste |
| Resultado Esperado | Comportamento esperado do sistema apos a execucao |
| Resultado Obtido | Comportamento real observado durante a execucao (preenchido apos execucao) |
| Evidencia | Link para print ou log de execucao (preenchido apos execucao) |

---

### Particoes de Equivalencia (quando aplicavel)

| Classe | Tipo | Valores de Exemplo | Valida |
|--------|------|-------------------|--------|
| Classe 1 | Valida | Exemplo de valor valido | Sim |
| Classe 2 | Invalida | Exemplo de valor invalido | Nao |

---

### Valores de Borda (quando aplicavel)

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Minimo valido | Valor no limite inferior valido | Sistema aceita |
| Abaixo do minimo | Valor abaixo do limite inferior | Sistema rejeita |
| Maximo valido | Valor no limite superior valido | Sistema aceita |
| Acima do maximo | Valor acima do limite superior | Sistema rejeita |

---

### Tabela de Decisao (quando aplicavel)

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Condicao 1 | V | V | F | F |
| Condicao 2 | V | F | V | F |
| Acao esperada | Acao A | Acao B | Acao C | Acao D |

---

## 3. Instrucoes de Preenchimento

### Como identificar o ID

Os IDs dos casos de teste seguem o padrao:

| Formato | Significado |
|---------|-------------|
| CT-PE-XX | Caso de teste usando Particao de Equivalencia |
| CT-AVB-XX | Caso de teste usando Analise de Valor de Borda |
| CT-TD-XX | Caso de teste usando Tabela de Decisao |

Onde XX e o numero sequencial do caso de teste.

### Como escolher a tecnica

| Situacao | Tecnica Recomendada |
|----------|-------------------|
| Campo com faixas de valores validos e invalidos | Particao de Equivalencia |
| Campo com limites numericos ou de tamanho | Analise de Valor de Borda |
| Funcionalidade com multiplas condicoes combinadas | Tabela de Decisao |

### Como definir o estado

| Estado | Quando usar |
|--------|-------------|
| P — Pendente | Caso de teste criado mas ainda nao implementado |
| C — Em construcao | Caso de teste sendo implementado |
| I — Implementado | Caso de teste implementado e pronto para execucao |
| A — Aprovado | Caso de teste executado e resultado esperado confirmado |
| R — Reprovado | Caso de teste executado e resultado divergiu do esperado |

---

## 4. Referencias

- CARPINETTI, Luiz Cesar Ribeiro. Gestao da qualidade. Sao Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
