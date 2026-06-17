# Modelagem: Filtro de Workspaces por Papel

**Técnica:** Particionamento de Equivalência

O componente `WorkspaceView` exibe uma lista de workspaces com três botões de filtro: **Todos**, **Admin** e **Membro**. Cada botão representa uma partição de equivalência distinta do estado de exibição.

| ID    | Partição            | Filtro  | Cards Esperados | Workspace(s) Visível(is)         |
|-------|---------------------|---------|-----------------|----------------------------------|
| TC-01 | Exibição completa   | Todos   | 2               | Vovó Joana + Tio Alberto         |
| TC-02 | Filtro por Admin    | Admin   | 1               | Cuidados com a Vovó Joana        |
| TC-03 | Filtro por Membro   | Membro  | 1               | Pós cirurgia do Tio Alberto      |

Cada partição cobre um comportamento distinto do componente. Não há sobreposição entre as partições. Um workspace tem papel único (`"Admin"` ou `"Membro"`).

---

# Implementação: Filtro de Workspaces

Script disponível no repositório em: `frontend/tests/robot/test1_filtro_workspace.robot`

**Pré-requisitos para execução:**

```bash
pip install robotframework robotframework-seleniumlibrary
```

ChromeDriver compatível com a versão do Chrome instalada deve estar no PATH. Opcionalmente, usar `webdriver-manager`:

```bash
pip install webdriver-manager
```

**Executar o teste:**

```bash
# Com o frontend rodando (npm run dev), execute:
robot tests/robot/test1_filtro_workspace.robot
```

O Robot Framework gera os arquivos `log.html`, `report.html` e `output.xml` no diretório de execução.

---

# Relatório: Filtro de Workspaces por Papel

**Data de execução:** 16/06/2026
**Ambiente:** `http://localhost:5173` - Vite dev server local  
**Browser:** Chrome  

| ID    | Descrição                                        | Esperado                          | Obtido      | Status  |
|-------|--------------------------------------------------|-----------------------------------|-------------|---------|
| TC-01 | Filtro "Todos" exibe 2 cards                     | 2 cards visíveis                  | 2 cards visíveis | OK |
| TC-02 | Filtro "Admin" exibe apenas workspace Admin      | 1 card - Cuidados com a Vovó Joana | 1 card - Cuidados com a Vovó Joana | OK |
| TC-03 | Filtro "Membro" exibe apenas workspace Membro    | 1 card - Pós cirurgia do Tio Alberto | 1 card - Pós cirurgia do Tio Alberto | OK |

**Evidências:**

<img width="1056" height="323" alt="image" src="https://github.com/user-attachments/assets/3e710978-09a7-4686-9986-c1a59bc8137b" />

<img width="1893" height="654" alt="image" src="https://github.com/user-attachments/assets/afad7bc3-b406-44ef-854f-f877c75b1be8" />

---

# Modelagem: Conteúdo dos Cards de Workspace

**Técnica:** Particionamento de Equivalência

Cada card de workspace exibe dados de um objeto `Workspace`. A variável de particionamento é o campo `papel`, que pode ser `"Admin"` ou `"Membro"`. Para cada partição, verifica-se que todos os campos obrigatórios são renderizados corretamente.

| ID    | Partição             | Workspace Testado              | Campos Verificados                              |
|-------|----------------------|--------------------------------|-------------------------------------------------|
| TC-04 | Card com papel Admin  | Cuidados com a Vovó Joana     | nome, criador, pessoaAcompanhada, membros, papel |
| TC-05 | Card com papel Membro | Pós cirurgia do Tio Alberto   | nome, criador, pessoaAcompanhada, membros, papel |

Os valores esperados são determinados pelo mock em `workspaceService.ts`.

---

# Implementação: Conteúdo dos Cards

Script disponível no repositório em: `frontend/tests/robot/test2_conteudo_card.robot`

**Pré-requisitos:** mesmos do anterior.

**Executar o teste:**

```bash
robot tests/robot/test2_conteudo_card.robot
```

---

# Relatório: Conteúdo dos Cards de Workspace

**Data de execução:** 16/06/2026
**Ambiente:** `http://localhost:5173` - Vite dev server local  
**Browser:** Chrome  

| ID    | Descrição                                | Esperado                                         | Obtido      | Status  |
|-------|------------------------------------------|--------------------------------------------------|-------------|---------|
| TC-04 | Card Admin exibe todos os dados corretos | nome, criador, Joana, 3 membros, chip "Admin"    | nome, criador, Joana, 3 membros, chip "Admin" | OK |
| TC-05 | Card Membro exibe todos os dados corretos | nome, criador, Alberto, 5 membros, chip "Membro" | nome, criador, Joana, 3 membros, chip "Admin" | OK |

**Evidências:**

<img width="1050" height="299" alt="image" src="https://github.com/user-attachments/assets/170b213e-fde3-434e-a3e6-e1d4397f55d0" />

<img width="1884" height="667" alt="image" src="https://github.com/user-attachments/assets/c3d7e1f6-35eb-40f0-b7cd-f63e67fc70b9" />