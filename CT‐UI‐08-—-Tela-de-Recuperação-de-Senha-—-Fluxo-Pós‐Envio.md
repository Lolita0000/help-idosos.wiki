# Tela de Recuperação de Senha — Fluxo Pós-Envio

**Responsável:** Ludmila Alves  
**Técnica:** Tabela de Decisão  
**Ferramenta:** Robot Framework + SeleniumLibrary

---

## Modelagem

### Interface

Após informar um e-mail válido e clicar em **Enviar link de recuperação**, a tela de recuperação de senha (`/recuperar-senha`) transiciona para uma tela de confirmação que exibe:

- Ícone de check verde
- Mensagem **"E-mail enviado!"**
- O e-mail informado em destaque
- Dicas caso o e-mail não chegue
- Botão **"Tentar outro e-mail"** (reseta o formulário)
- Link **"Voltar para o Login"**

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| R1 — E-mail válido enviado | S | S | S |
| R2 — Tela de confirmação exibida | S | S | S |
| R3 — Clicar em "Tentar outro e-mail" | N | **S** | N |
| R4 — Clicar em "Voltar para o Login" | N | N | **S** |
| **Resultado esperado** | Confirmação com e-mail exibido | Formulário resetado | Navega para `/login` |

### Casos de Teste Derivados

**CT01 — Tela de confirmação exibida com e-mail correto**

| Elemento | Esperado |
|----------|----------|
| Mensagem "E-mail enviado!" | Visível |
| E-mail `joao@email.com` | Visível na mensagem |

Resultado esperado: A tela de confirmação é exibida com a mensagem e o e-mail informado em destaque.

---

**CT02 — Botão "Tentar outro e-mail" reseta o formulário**

| Ação | Esperado |
|------|----------|
| Clicar em "Tentar outro e-mail" | Campo de e-mail exibido e vazio |

Resultado esperado: O sistema retorna ao formulário inicial com o campo de e-mail limpo.

---

**CT03 — Link "Voltar para o Login" navega para a tela de login**

| Elemento | Esperado |
|----------|----------|
| Link "Voltar para o Login" | Visível na tela de confirmação |
| Clique no link | Navega para `/login` |

Resultado esperado: O sistema redireciona o usuário para a tela de login.

---

## Implementação

O script de automação está disponível em: [`tests/recuperar_senha_fluxo.robot`](../blob/main/tests/recuperar_senha_fluxo.robot)

Comando de execução:

```bash
robot tests/recuperar_senha_fluxo.robot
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
| CT01 | Confirmação exibida com e-mail correto | "E-mail enviado!" + e-mail visível | "E-mail enviado!" + e-mail visível | ✅ Aprovado |
| CT02 | Botão "Tentar outro e-mail" reseta o formulário | Campo de e-mail vazio | Campo de e-mail vazio | ✅ Aprovado |
| CT03 | Link "Voltar para o Login" redireciona para login | Navegar para `/login` | Navegou para `/login` | ✅ Aprovado |

### Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

### Evidências

**CT01 — Tela de confirmação com e-mail exibido**

<img width="1100" height="580" alt="ui08_ct01_pass" src="https://github.com/user-attachments/assets/c67b7b0c-7c39-49d4-8dce-5ef50ccd090d" />

---

**CT02 — Formulário resetado ao clicar em "Tentar outro e-mail"**

<img width="1100" height="580" alt="ui08_ct02_pass" src="https://github.com/user-attachments/assets/4240dfb6-3468-4629-a25a-ddffdb5cd9ae" />

---

**CT03 — Redirecionamento para tela de login**

<img width="1100" height="580" alt="ui08_ct03_pass" src="https://github.com/user-attachments/assets/1afe9a55-bc3e-409f-8be1-d45dfde6df48" />

---

### Arquivos gerados pelo Robot Framework

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../blob/main/tests/results/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/main/tests/results/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/main/tests/results/output.xml) |

**Conclusão:** Todos os casos de teste foram executados com sucesso. O fluxo pós-envio da tela de recuperação de senha funciona corretamente: a confirmação é exibida com o e-mail informado, o botão "Tentar outro e-mail" reseta o formulário e o link de login realiza a navegação esperada.
