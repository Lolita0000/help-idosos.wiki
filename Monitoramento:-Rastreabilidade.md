# Monitoramento: Rastreabilidade

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026

---

## 1. Introducao

Esta pagina apresenta a matriz de rastreabilidade do sistema Elo de Cuidado, relacionando os testes de aceite (T) e os testes de controle de falha (TF) com os requisitos funcionais (R) e os modos de falha (F) identificados na analise FMEA.

Estados dos testes:

| Estado | Significado |
|--------|-------------|
| P | Pendente |
| C | Em construcao |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Nao se aplica |

---

## 2. Indice de Requisitos

| Codigo | Requisito |
|--------|-----------|
| R1 | HU-01 — Criar workspace |
| R2 | HU-02 — Cadastrar e autenticar usuario |
| R3 | HU-03 — Entrar por convite |
| R4 | HU-04 — Registrar entrada no diario |
| R5 | HU-05 — Solicitar exclusao de dados (LGPD) |
| R6 | HU-06 — Editar registro |
| R7 | HU-07 — Excluir registro |
| R8 | HU-08 — Visualizar historico |
| R9 | HU-09 — Gerar PDF |
| R10 | HU-10 — Redefinir senha de membro |
| R11 | HU-11 — Registrar observacoes como sujeito |
| R12 | HU-12 — Criar workspace pessoal |

---

## 3. Indice de Modos de Falha

| Codigo | Modo de Falha | RPN |
|--------|---------------|-----|
| F1 | Token JWT nao validado | 81 |
| F2 | Cadastro com e-mail duplicado | 84 |
| F3 | Senha fraca aceita | 140 |
| F4 | Sessao nao encerrada apos logout | 128 |
| F5 | Dados de perfil sem confirmacao de senha | 84 |
| F6 | author_id incorreto | 72 |
| F7 | Categoria de entrada invalida | 54 |
| F8 | Historico exibe registros deletados | 42 |
| F9 | Filtro por categoria incorreto | 36 |
| F10 | AuditLog incompleto | 128 |
| F11 | PDF com dados de workspace errado | 54 |
| F12 | PDF bloqueia a interface | 100 |
| F13 | PDF gerado sem registros | 54 |
| F14 | Convite gerado por nao-admin | 72 |
| F15 | Perda de dados com reinicializacao Docker | 72 |
| F16 | Desempenho acima de 150ms | 96 |
| F17 | Incompatibilidade com Firefox ou Edge | 100 |
| F18 | Interface nao responsiva em dispositivos moveis | 84 |
| F19 | Mensagens de erro genericas | 75 |
| F20 | Tempo de carregamento inicial elevado | 60 |
| F21 | Acesso a workspace nao autorizado | 81 |
| F22 | Dados de saude expostos em logs | 120 |
| F23 | Transferencia para usuario invalido | 48 |
| F24 | Indisponibilidade acima do limite | 96 |
| F25 | Vazamento de memoria | 84 |
| F26 | Workspace sem sujeito acompanhado | 63 |
| F27 | Exclusao fisica em vez de logica | 96 |
| F28 | LGPD dados incompletos | 90 |
| F29 | Admin exclui conta sem transferir administracao | 96 |
| F30 | Link de redefinicao de senha reutilizado | 72 |
| F31 | Edicao por nao-autor | 81 |
| F32 | Edicao sem indicacao visual | 42 |
| F33 | Membro comum exclui registro alheio | 72 |
| F34 | Exclusao sem confirmacao | 42 |
| F35 | Timestamp manipulado pelo cliente | 96 |
| F36 | Sem bloqueio por forca bruta | 128 |
| F37 | Entradas do sujeito sem destaque visual | 30 |
| F38 | Workspace pessoal sem flag is_subject | 63 |
| F39 | Codigo de convite expirado aceito | 72 |
| F40 | Entrada com campos em branco | 84 |
| F41 | Membro removido acessa workspace | 81 |
| F42 | PDF com registros deletados | 63 |
| F43 | Escalabilidade insuficiente | 112 |
| F44 | Erro de validacao sem feedback | 72 |
| F45 | Backup automatico nao configurado | 135 |

---

## 4. Matriz de Rastreabilidade — Testes de Aceite x Requisitos

| Teste | Descricao | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 | R12 |
|-------|-----------|----|----|----|----|----|----|----|----|----|----|-----|-----|
| T1 | Criar workspace com dados validos | P | - | - | - | - | - | - | - | - | - | - | - |
| T2 | Criar workspace sem sujeito | P | - | - | - | - | - | - | - | - | - | - | - |
| T3 | Cancelar criacao de workspace | P | - | - | - | - | - | - | - | - | - | - | - |
| T4 | Workspace com nome duplicado | P | - | - | - | - | - | - | - | - | - | - | - |
| T5 | Criar workspace e ser admin | P | - | - | - | - | - | - | - | - | - | - | - |
| T6 | Cadastrar usuario com dados validos | - | P | - | - | - | - | - | - | - | - | - | - |
| T7 | Login com credenciais validas | - | P | - | - | - | - | - | - | - | - | - | - |
| T8 | Login com senha incorreta | - | P | - | - | - | - | - | - | - | - | - | - |
| T9 | Cadastro com campos em branco | - | P | - | - | - | - | - | - | - | - | - | - |
| T10 | Cadastro com senhas diferentes | - | P | - | - | - | - | - | - | - | - | - | - |
| T11 | Ingressar com convite valido | - | - | P | - | - | - | - | - | - | - | - | - |
| T12 | Ingressar com convite expirado | - | - | P | - | - | - | - | - | - | - | - | - |
| T13 | Ingressar com convite invalido | - | - | P | - | - | - | - | - | - | - | - | - |
| T14 | Ingressar em workspace ja participante | - | - | P | - | - | - | - | - | - | - | - | - |
| T15 | Ingressar com campo em branco | - | - | P | - | - | - | - | - | - | - | - | - |
| T16 | Registrar entrada com sucesso | - | - | - | P | - | - | - | - | - | - | - | - |
| T17 | Registrar entrada sem campos obrigatorios | - | - | - | P | - | - | - | - | - | - | - | - |
| T18 | Registro associado automaticamente ao autor | - | - | - | P | - | - | - | - | - | - | - | - |
| T19 | Registro com categoria selecionada | - | - | - | P | - | - | - | - | - | - | - | - |
| T20 | Registro aparece no historico | - | - | - | P | - | - | - | - | - | - | - | - |
| T21 | Solicitar exclusao de dados com confirmacao | - | - | - | - | P | - | - | - | - | - | - | - |
| T22 | Cancelar solicitacao de exclusao | - | - | - | - | P | - | - | - | - | - | - | - |
| T23 | Exclusao bloqueada para admin com membros | - | - | - | - | P | - | - | - | - | - | - | - |
| T24 | Dados removidos completamente | - | - | - | - | P | - | - | - | - | - | - | - |
| T25 | Sessao encerrada apos exclusao | - | - | - | - | P | - | - | - | - | - | - | - |
| T26 | Editar registro como autor | - | - | - | - | - | P | - | - | - | - | - | - |
| T27 | Tentar editar registro de outro membro | - | - | - | - | - | P | - | - | - | - | - | - |
| T28 | Editar com campos obrigatorios vazios | - | - | - | - | - | P | - | - | - | - | - | - |
| T29 | Cancelar edicao sem salvar | - | - | - | - | - | P | - | - | - | - | - | - |
| T30 | Registro exibe indicacao de editado | - | - | - | - | - | P | - | - | - | - | - | - |
| T31 | Excluir registro como autor | - | - | - | - | - | - | P | - | - | - | - | - |
| T32 | Excluir registro como administrador | - | - | - | - | - | - | P | - | - | - | - | - |
| T33 | Tentar excluir sem permissao | - | - | - | - | - | - | P | - | - | - | - | - |
| T34 | Cancelar exclusao no modal | - | - | - | - | - | - | P | - | - | - | - | - |
| T35 | Registro nao aparece apos exclusao | - | - | - | - | - | - | P | - | - | - | - | - |
| T36 | Visualizar historico com registros | - | - | - | - | - | - | - | P | - | - | - | - |
| T37 | Visualizar historico vazio | - | - | - | - | - | - | - | P | - | - | - | - |
| T38 | Filtrar historico por categoria | - | - | - | - | - | - | - | P | - | - | - | - |
| T39 | Filtrar historico por autor | - | - | - | - | - | - | - | P | - | - | - | - |
| T40 | Acessar historico sem pertencer ao workspace | - | - | - | - | - | - | - | P | - | - | - | - |
| T41 | Gerar PDF com registros disponiveis | - | - | - | - | - | - | - | - | P | - | - | - |
| T42 | Gerar PDF sem registros | - | - | - | - | - | - | - | - | P | - | - | - |
| T43 | PDF disponibilizado para download | - | - | - | - | - | - | - | - | P | - | - | - |
| T44 | Interface nao trava durante geracao | - | - | - | - | - | - | - | - | P | - | - | - |
| T45 | PDF nao inclui registros excluidos | - | - | - | - | - | - | - | - | P | - | - | - |

---

## 5. Matriz de Rastreabilidade — Testes de Controle x Modos de Falha

### Pedro — TF1 a TF5 (F1 a F5)

| Teste | Descricao | F1 | F2 | F3 | F4 | F5 |
|-------|-----------|----|----|----|----|-----|
| TF1 | Validacao do Token JWT | P | - | - | - | - |
| TF2 | Cadastro com e-mail duplicado | - | P | - | - | - |
| TF3 | Senha fraca no cadastro | - | - | P | - | - |
| TF4 | Token apos logout | - | - | - | P | - |
| TF5 | Alteracao de dados sem confirmacao | - | - | - | - | P |

---

### Gabriel — TF6 a TF10 (F6 a F10)

| Teste | Descricao | F6 | F7 | F8 | F9 | F10 |
|-------|-----------|----|----|----|----|-----|
| TF6 | Autoria do registro | P | - | - | - | - |
| TF7 | Categoria invalida na entrada | - | P | - | - | - |
| TF8 | Registros deletados no historico | - | - | P | - | - |
| TF9 | Filtro por categoria | - | - | - | P | - |
| TF10 | Registro no AuditLog | - | - | - | - | P |

---

### Anna — TF11 a TF15 (F11 a F15)

| Teste | Descricao | F11 | F12 | F13 | F14 | F15 |
|-------|-----------|-----|-----|-----|-----|-----|
| TF11 | PDF com dados do workspace correto | P | - | - | - | - |
| TF12 | Geracao assincrona de PDF | - | P | - | - | - |
| TF13 | PDF sem registros no periodo | - | - | P | - | - |
| TF14 | Convite por nao-admin | - | - | - | P | - |
| TF15 | Persistencia apos reinicializacao Docker | - | - | - | - | P |

---

### Ana — TF16 a TF20 (F16 a F20)

| Teste | Descricao | F16 | F17 | F18 | F19 | F20 |
|-------|-----------|-----|-----|-----|-----|-----|
| TF16 | Desempenho das operacoes principais | P | - | - | - | - |
| TF17 | Compatibilidade entre navegadores | - | P | - | - | - |
| TF18 | Responsividade em dispositivos moveis | - | - | P | - | - |
| TF19 | Mensagens de erro ao usuario | - | - | - | P | - |
| TF20 | Tempo de carregamento inicial | - | - | - | - | P |

---

### Flavio — TF21 a TF25 (F21 a F25)

| Teste | Descricao | F21 | F22 | F23 | F24 | F25 |
|-------|-----------|-----|-----|-----|-----|-----|
| TF21 | Acesso a workspace nao autorizado | P | - | - | - | - |
| TF22 | Dados sensiveis em logs | - | P | - | - | - |
| TF23 | Transferencia para usuario invalido | - | - | P | - | - |
| TF24 | Monitoramento de disponibilidade | - | - | - | P | - |
| TF25 | Vazamento de memoria | - | - | - | - | P |

---

### Jair — TF26 a TF30 (F26 a F30)

| Teste | Descricao | F26 | F27 | F28 | F29 | F30 |
|-------|-----------|-----|-----|-----|-----|-----|
| TF26 | Workspace sem sujeito acompanhado | P | - | - | - | - |
| TF27 | Exclusao logica de registros | - | P | - | - | - |
| TF28 | Exclusao completa de dados LGPD | - | - | P | - | - |
| TF29 | Bloqueio para admin com membros ativos | - | - | - | P | - |
| TF30 | Link de redefinicao de senha | - | - | - | - | P |

---

### Derick — TF31 a TF35 (F31 a F35)

| Teste | Descricao | F31 | F32 | F33 | F34 | F35 |
|-------|-----------|-----|-----|-----|-----|-----|
| TF31 | Edicao por nao-autor | P | - | - | - | - |
| TF32 | Indicacao visual de edicao | - | P | - | - | - |
| TF33 | Exclusao por membro sem permissao | - | - | P | - | - |
| TF34 | Confirmacao antes da exclusao | - | - | - | P | - |
| TF35 | Timestamp gerado pelo servidor | - | - | - | - | P |

---

### Leticia — TF36 a TF40 (F36 a F40)

| Teste | Descricao | F36 | F37 | F38 | F39 | F40 |
|-------|-----------|-----|-----|-----|-----|-----|
| TF36 | Bloqueio por forca bruta | P | - | - | - | - |
| TF37 | Destaque visual de entradas do sujeito | - | P | - | - | - |
| TF38 | Workspace pessoal com flag is_subject | - | - | P | - | - |
| TF39 | Codigo de convite expirado | - | - | - | P | - |
| TF40 | Entrada com campos em branco | - | - | - | - | P |

---

### Maria Sabrina — TF41 a TF45 (F41 a F45)

| Teste | Descricao | F41 | F42 | F43 | F44 | F45 |
|-------|-----------|-----|-----|-----|-----|-----|
| TF41 | Acesso de membro removido | P | - | - | - | - |
| TF42 | PDF sem registros deletados | - | P | - | - | - |
| TF43 | Carga com 1000 usuarios simultaneos | - | - | P | - | - |
| TF44 | Feedback de erro de validacao | - | - | - | P | - |
| TF45 | Backup automatico do banco de dados | - | - | - | - | P |

---

## 6. Referencias

- CARPINETTI, Luiz Cesar Ribeiro. Gestao da qualidade. Sao Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software — Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.
