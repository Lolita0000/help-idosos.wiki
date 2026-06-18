# Teste de Interface — Tela de Recuperação de Senha

**Responsável:** Ludmila Alves  
**Técnica:** Particionamento de Equivalência  
**Ferramenta:** Robot Framework + SeleniumLibrary

---

## Modelagem

### Interface

A tela de recuperação de senha (`/recuperar-senha`) contém um campo de **e-mail** e o botão **Enviar link de recuperação**. Ao submeter com um e-mail válido, a tela transiciona para uma tela de confirmação exibindo a mensagem "E-mail enviado!" e o e-mail informado. Quando o campo está vazio, o botão permanece desabilitado.

### Partições de Equivalência — Campo E-mail

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail válido | Campo preenchido com e-mail no formato correto | Tela de confirmação: "E-mail enviado!" |
| P2 | E-mail vazio | Campo não preenchido | Botão de envio desabilitado |

### Casos de Teste Derivados

**CT01 — Envio de link com e-mail válido**

| Campo | Valor |
|-------|-------|
| E-mail | joao@email.com |

Resultado esperado: Sistema exibe a tela de confirmação com a mensagem `E-mail enviado!`

---

**CT02 — Campo e-mail vazio**

| Campo | Valor |
|-------|-------|
| E-mail | *(vazio)* |

Resultado esperado: O botão **Enviar link de recuperação** permanece desabilitado enquanto o campo estiver vazio.

---

## Implementação

O script de automação está disponível em: [`tests/recuperar_senha.robot`](../blob/main/tests/recuperar_senha.robot)

Comando de execução:

```bash
robot tests/recuperar_senha.robot
```

---

## Relatório de Execução

**Ferramenta:** Robot Framework  
**Biblioteca:** SeleniumLibrary  
**Navegador:** Google Chrome  
**Ambiente:** Localhost  
**URL:** http://localhost:3000/recuperar-senha  
**Data de execução:** 18/06/2026  

| ID | Descrição | Resultado Esperado | Resultado Obtido | Status |
|----|-----------|--------------------|------------------|--------|
| CT01 | E-mail válido | Exibe "E-mail enviado!" | Exibe "E-mail enviado!" | ✅ Aprovado |
| CT02 | Campo e-mail vazio | Botão desabilitado | Botão desabilitado | ✅ Aprovado |

### Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

### Evidências

**CT01 — E-mail válido — confirmação exibida**

<img width="1100" height="620" alt="recuperar_ct01_pass" src="https://github.com/user-attachments/assets/c686fef2-ba09-4824-8fac-643b1c2da2ba" />

---

**CT02 — Campo vazio — botão desabilitado**

<img width="1100" height="620" alt="recuperar_ct02_pass" src="https://github.com/user-attachments/assets/17ac3857-0786-4fe5-84b2-2c35c3605c2f" />

---

### Arquivos gerados pelo Robot Framework

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../blob/main/tests/results/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/main/tests/results/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/main/tests/results/output.xml) |

**Conclusão:** Ambos os casos de teste foram executados com sucesso. A tela de recuperação de senha exibe corretamente a confirmação ao receber um e-mail válido e mantém o botão de envio desabilitado quando o campo está vazio, garantindo que o fluxo de recuperação não seja disparado sem um e-mail informado.
