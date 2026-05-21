**Responsável:** Pedro Antônio Aires Coelho

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-02 |
| Título | Cadastro com senha fraca e senha forte |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Controle de Falha |
| Referência | TF3 — Senha fraca no cadastro |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuário |
| Modo de Falha | F3 — Senha fraca aceita |
| Responsável | Pedro Antônio Aires Coelho |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema rejeita senhas fracas e aceita apenas senhas que atendam aos critérios mínimos de segurança.

### Partições de Equivalência

| Classe | Tipo | Senha | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Válida — senha com mínimo de 8 caracteres contendo letras maiúsculas, minúsculas, números e caractere especial | Senha@2026 | Cadastro realizado com sucesso |
| Classe 2 | Inválida — senha sem caracteres especiais e sem letras maiúsculas | 123456 | Sistema rejeita e exibe mensagem de senha fraca |
| Classe 3 | Inválida — senha com menos de 8 caracteres | abc | Sistema rejeita por tamanho insuficiente |
| Classe 4 | Inválida — campo de senha não preenchido | (em branco) | Campo destacado como obrigatório |

### Casos de Teste

| Caso | Senha | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | Senha@2026 | Cadastro realizado | A verificar | P |
| 2 | 123456 | Senha rejeitada | A verificar | P |
| 3 | abc | Senha rejeitada | A verificar | P |
| 4 | (em branco) | Campo obrigatório | A verificar | P |