---

## Relatório: Tela de Cadastro

-Responsável: Letícia Rodrigues de Souza

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Local (localhost) |
| URL | http://localhost:5176 |
| Data de execução | 17/06/2026 |

### Casos de Teste e Evidências

**CT-01 — Cadastro com dados válidos**

Resultado esperado: Formulário enviado com sucesso

Resultado obtido: Formulário enviado com sucesso

Status: Aprovado

[IMAGEM CT-01]

---

**CT-02 — Verificar visibilidade da senha**

Resultado esperado: Campo senha muda de `password` para `text` ao clicar no ícone

Resultado obtido: Campo permaneceu como `password` após clique

Status: Reprovado

[IMAGEM CT-02]

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 1 | 1 |

## Evidências:

- CT-01 — Cadastro com dados válidos e CT-02 — Verificar visibilidade da senha:

<img width="1600" height="808" alt="image" src="https://github.com/user-attachments/assets/c13e142f-a802-4e37-881f-9e675515e202" />


### Conclusão

O CT-01 confirmou o comportamento esperado do formulário de cadastro, executando o fluxo completo com dados válidos. O CT-02 revelou um bug na interface: o ícone de visibilidade da senha não altera o tipo do campo de `password` para `text` ao ser clicado, indicando que a funcionalidade de mostrar/ocultar senha não está funcionando corretamente.