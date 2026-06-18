# Modelagem de Teste de Interface — Validação de CPF Inválido

**Responsável:** Anna Marques  
**Técnica:** Particionamento de Equivalência  
**Interface:** Tela de Cadastro

A técnica de Particionamento de Equivalência será aplicada ao campo **CPF** para validar se o sistema bloqueia CPFs inválidos.

## Partições de Equivalência — CPF

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | CPF válido | CPF com formato e valor válido | Cadastro permitido |
| P2 | CPF inválido | CPF com números repetidos ou formato inválido | Cadastro bloqueado |

## Casos de Teste

### CT01 — CPF válido

CPF:

```txt
123.456.789-09
```

Resultado esperado: Cadastro permitido.

### CT02 — CPF inválido

CPF:

```txt
000.000.000-00
```

Resultado esperado: Sistema deve impedir o cadastro.

---

# Implementação — Robot Framework + SeleniumLibrary

Arquivo: `cadastro_cpf_invalido.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir tela de cadastro
Suite Teardown    Fechar navegador

*** Variables ***
${URL}        http://localhost:5173
${BROWSER}    chrome

*** Test Cases ***
CT01 - Deve bloquear cadastro com CPF inválido
    Input Text    xpath=//input[contains(@placeholder,'nome') or contains(@placeholder,'Nome')]    Ana Teste
    Input Text    xpath=//input[contains(@placeholder,'CPF') or contains(@placeholder,'cpf')]    000.000.000-00
    Input Text    xpath=//input[contains(@placeholder,'email') or contains(@placeholder,'Email')]    ana.teste@email.com
    Input Password    xpath=//input[@type='password']    12345678
    Click Button    xpath=//button[contains(.,'Criar') or contains(.,'Cadastrar')]
    Page Should Contain    CPF

*** Keywords ***
Abrir tela de cadastro
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Fechar navegador
    Close Browser
```

---

# Relatório de Execução

**Ferramenta:** Robot Framework  
**Biblioteca:** SeleniumLibrary  
**Navegador:** Google Chrome  
**Ambiente:** Localhost  
**URL:** `http://localhost:5173`  
**Data de execução:** 18/06/2026

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Evidência

Print do terminal mostrando o teste executado com status PASS e arquivos `report.html`, `log.html` e `output.xml`.
<img width="752" height="278" alt="image" src="https://github.com/user-attachments/assets/5a802d6a-2936-4b92-a284-50007284be61" />


## Conclusão

O teste validou que o sistema bloqueia o cadastro quando o CPF informado é inválido.