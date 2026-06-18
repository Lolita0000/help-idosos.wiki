# Teste de Interface — Tela de Cadastro

**Responsável:** Ludmila Alves  
**Técnica:** Tabela de Decisão  
**Ferramenta:** Robot Framework + SeleniumLibrary

---

## Modelagem

### Interface

A tela de cadastro (`/`) contém os campos: **Nome completo**, **CPF**, **E-mail**, **Senha** e **Confirmar senha**, além do checkbox de aceite dos termos e o botão **Registrar**.

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| R1 — Nome preenchido | S | **N** | S | S |
| R2 — CPF preenchido | S | S | S | S |
| R3 — E-mail válido | S | S | **N** | S |
| R4 — Senha ≥ 8 caracteres | S | S | S | **N** |
| R5 — Termos aceitos | S | S | S | S |
| **Resultado esperado** | Cadastro realizado com sucesso | Nome obrigatório | E-mail inválido | Senha deve ter no mínimo 8 caracteres |

### Casos de Teste Derivados

**CT01 — Cadastro com dados válidos**

| Campo | Valor |
|-------|-------|
| Nome completo | João Silva |
| CPF | 123.456.789-09 |
| E-mail | joao@email.com |
| Senha | 12345678 |
| Confirmar senha | 12345678 |
| Termos | Aceito |

Resultado esperado: `Cadastro realizado com sucesso`

---

**CT02 — Nome obrigatório**

| Campo | Valor |
|-------|-------|
| Nome completo | *(vazio)* |
| CPF | 123.456.789-09 |
| E-mail | joao@email.com |
| Senha | 12345678 |
| Confirmar senha | 12345678 |
| Termos | Aceito |

Resultado esperado: `Nome obrigatório`

---

**CT03 — E-mail inválido**

| Campo | Valor |
|-------|-------|
| Nome completo | João Silva |
| CPF | 123.456.789-09 |
| E-mail | joaoemail.com |
| Senha | 12345678 |
| Confirmar senha | 12345678 |
| Termos | Aceito |

Resultado esperado: `E-mail inválido`

---

**CT04 — Senha com menos de 8 caracteres**

| Campo | Valor |
|-------|-------|
| Nome completo | João Silva |
| CPF | 123.456.789-09 |
| E-mail | joao@email.com |
| Senha | 123 |
| Confirmar senha | 123 |
| Termos | Aceito |

Resultado esperado: `Senha deve ter no mínimo 8 caracteres`

---

## Implementação

O script de automação está disponível em: [`tests/cadastro.robot`](../blob/main/tests/cadastro.robot)

Comando de execução:

```bash
robot tests/cadastro.robot
```

---

## Relatório de Execução

**Ferramenta:** Robot Framework  
**Biblioteca:** SeleniumLibrary  
**Navegador:** Google Chrome  
**Ambiente:** Localhost  
**URL:** http://localhost:3000/  
**Data de execução:** 18/06/2026  

| ID | Descrição | Resultado Esperado | Resultado Obtido | Status |
|----|-----------|--------------------|------------------|--------|
| CT01 | Cadastro com dados válidos | Cadastro realizado com sucesso | Cadastro realizado com sucesso | ✅ Aprovado |
| CT02 | Nome obrigatório | Nome obrigatório | Nome obrigatório | ✅ Aprovado |
| CT03 | E-mail inválido | E-mail inválido | E-mail inválido | ✅ Aprovado |
| CT04 | Senha com menos de 8 caracteres | Senha deve ter no mínimo 8 caracteres | Senha deve ter no mínimo 8 caracteres | ✅ Aprovado |

### Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

### Evidências

**CT01 — Cadastro com dados válidos (200)**

<img width="1100" height="620" alt="cadastro_ct01_pass" src="https://github.com/user-attachments/assets/c37a822b-5455-4a7b-8627-c3c3b817de35" />

---


**CT02 — Nome obrigatório (400)**

<img width="1100" height="620" alt="cadastro_ct02_pass" src="https://github.com/user-attachments/assets/d7f59c68-138f-4e30-8564-c2181f2524bd" />


---

**CT03 — E-mail inválido (400)**

<img width="1100" height="620" alt="cadastro_ct03_pass" src="https://github.com/user-attachments/assets/62dd0231-984e-4775-bcad-ff43ca449c06" />


---

**CT04 — Senha inválida (400)**

<img width="1100" height="620" alt="cadastro_ct04_pass" src="https://github.com/user-attachments/assets/70cd8a93-272f-456a-9ec5-6ee1e430d9ee" />


---

### Arquivos gerados pelo Robot Framework

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../blob/main/tests/results/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/main/tests/results/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/main/tests/results/output.xml) |

**Conclusão:** Todos os casos de teste foram executados com sucesso. A tela de cadastro responde corretamente às validações de nome obrigatório, e-mail inválido e senha com comprimento insuficiente, além de permitir o cadastro quando todos os dados são válidos.
