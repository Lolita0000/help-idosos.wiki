**Responsável:** Pedro Antonio Aires Coelho

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-02 |
| Titulo | Cadastro com senha fraca e senha forte |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF3 — Senha fraca no cadastro |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F3 — Senha fraca aceita |
| Responsavel | Pedro Antonio Aires Coelho |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema rejeita senhas fracas e aceita apenas senhas que atendam aos criterios minimos de seguranca.

### Particoes de Equivalencia

| Classe | Tipo | Senha | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Valida | Senha@2026 | Cadastro realizado com sucesso |
| Classe 2 | Invalida | 123456 | Sistema rejeita e exibe mensagem de senha fraca |
| Classe 3 | Invalida | abc | Sistema rejeita por tamanho insuficiente |
| Classe 4 | Invalida | (em branco) | Campo destacado como obrigatorio |

### Casos de Teste

| Caso | Senha | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | Senha@2026 | Cadastro realizado | A verificar | P |
| 2 | 123456 | Senha rejeitada | A verificar | P |
| 3 | abc | Senha rejeitada | A verificar | P |
| 4 | (em branco) | Campo obrigatorio | A verificar | P |