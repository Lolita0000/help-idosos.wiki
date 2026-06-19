# Tela Inicial — Navegação para Cadastro

**Responsável:** Ludmila Alves  
**Técnica:** Particionamento de Equivalência  
**Ferramenta:** Robot Framework + SeleniumLibrary

---

## Modelagem

### Interface

A tela inicial (`/`) exibe o logo do **Elo de Cuidado**, o slogan *"Cuidando de quem você ama, juntos"* e um botão **Começar**. Ao clicar no botão, o usuário deve ser redirecionado para a tela de cadastro (`/cadastro`).

### Partições de Equivalência — Interação com o Botão Começar

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Tela carregada corretamente | Todos os elementos visíveis | Botão Começar exibido |
| P2 | Clique no botão Começar | Usuário aciona a navegação | Redirecionamento para `/cadastro` |

### Casos de Teste Derivados

**CT01 — Tela inicial carregada com botão Começar visível**

| Elemento | Esperado |
|----------|----------|
| Título / slogan | Visível na página |
| Botão Começar | Visível e habilitado |

Resultado esperado: A tela inicial é exibida corretamente com o botão **Começar** visível.

---

**CT02 — Clique no botão Começar redireciona para cadastro**

| Ação | Esperado |
|------|----------|
| Clicar no botão Começar | Navegar para `/cadastro` |
| Tela de cadastro | Formulário "Criar conta" visível |

Resultado esperado: O sistema redireciona o usuário para a tela de cadastro e exibe o formulário de criação de conta.

---

## Implementação

O script de automação está disponível em: [`tests/tela_inicial.robot`](../blob/main/tests/tela_inicial.robot)

Comando de execução:

```bash
robot tests/tela_inicial.robot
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
| CT01 | Tela inicial carregada com botão Começar | Botão Começar visível | Botão Começar visível | ✅ Aprovado |
| CT02 | Clique em Começar redireciona para cadastro | Navegar para `/cadastro` | Navegou para `/cadastro` | ✅ Aprovado |

### Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

### Evidências

**CT01 — Tela inicial carregada com botão Começar visível**

<img width="1100" height="580" alt="ui07_ct01_pass" src="https://github.com/user-attachments/assets/df110665-5aa6-4b7a-8e5f-138f9cc07bec" />


---

**CT02 — Redirecionamento para tela de cadastro**

<img width="1100" height="580" alt="ui07_ct02_pass" src="https://github.com/user-attachments/assets/8a1db82f-b2ed-4122-b3d4-25c8755c66fa" />

---

### Arquivos gerados pelo Robot Framework

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../blob/main/tests/results/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/main/tests/results/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/main/tests/results/output.xml) |

**Conclusão:** Ambos os casos de teste foram executados com sucesso. A tela inicial exibe o botão **Começar** corretamente e a navegação para a tela de cadastro funciona conforme esperado ao clicar no botão.
