# Monitoramento: Rastreabilidade

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026

---

## 1. Introdução

Esta página apresenta a matriz de rastreabilidade do sistema Elo de Cuidado, relacionando os testes de aceite (T) e os testes de controle de falha (TF) com os requisitos funcionais (R) e os modos de falha (F).

Estados dos testes:

| Estado | Significado |
|--------|-------------|
| P | Pendente |
| C | Em construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se aplica |

---

## 2. Índice de Requisitos

| Código | Requisito |
|--------|-----------|
| R1 | HU-01 — Criar workspace |
| R2 | HU-02 — Cadastrar e autenticar usuário |
| R3 | HU-03 — Entrar por convite |
| R4 | HU-04 — Registrar entrada no diário |
| R5 | HU-05 — Solicitar exclusão de dados LGPD |
| R6 | HU-06 — Editar registro |
| R7 | HU-07 — Excluir registro |
| R8 | HU-08 — Visualizar histórico |
| R9 | HU-09 — Gerar PDF |
| R10 | HU-10 — Redefinir senha de membro |
| R11 | HU-11 — Registrar observações como sujeito |
| R12 | HU-12 — Criar workspace pessoal |

---

## 3. Índice de Modos de Falha

| Código | Modo de Falha |
|--------|---------------|
| F1 | Token JWT não validado |
| F2 | Cadastro com e-mail duplicado |
| F3 | Senha fraca aceita |
| F4 | Sessão não encerrada após logout |
| F5 | Dados de perfil sem confirmação de senha |
| F6 | author_id incorreto |
| F7 | Categoria de entrada invalida |
| F8 | Histórico exibe registros deletados |
| F9 | Filtro por categoria incorreto |
| F10 | AuditLog incompleto |
| F11 | PDF com dados de workspace errado |
| F12 | PDF bloqueia a interface |
| F13 | PDF gerado sem registros |
| F14 | Convite gerado por não-admin |
| F15 | Perda de dados com reinicialização Docker |
| F16 | Desempenho acima de 150ms |
| F17 | Incompatibilidade com Firefox ou Edge |
| F18 | Interface não responsiva |
| F19 | Mensagens de erro genéricas |
| F20 | Tempo de carregamento inicial elevado |
| F21 | Acesso a workspace não autorizado |
| F22 | Dados de saúde expostos em logs |
| F23 | Transferência para usuário invalido |
| F24 | Indisponibilidade acima do limite |
| F25 | Vazamento de memoria |
| F26 | Workspace sem sujeito acompanhado |
| F27 | Exclusão física em vez de logica |
| F28 | LGPD dados incompletos |
| F29 | Admin exclui conta sem transferir |
| F30 | Link de redefinição reutilizado |
| F31 | Edição por não-autor |
| F32 | Edição sem indicação visual |
| F33 | Membro comum exclui registro alheio |
| F34 | Exclusão sem confirmação |
| F35 | Timestamp manipulado pelo cliente |
| F36 | Sem bloqueio por forca bruta |
| F37 | Entradas do sujeito sem destaque visual |
| F38 | Workspace pessoal sem flag is_subject |
| F39 | Código de convite expirado aceito |
| F40 | Entrada com campos em branco |
| F41 | Membro removido acessa workspace |
| F42 | PDF com registros deletados |
| F43 | Escalabilidade insuficiente |
| F44 | Erro de validação sem feedback |
| F45 | Backup automático não configurado |

---

## 4. Matriz de Rastreabilidade — Testes x Requisitos (R1 a R12)

| Teste | Responsável | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 | R12 |
|-------|-------------|----|----|----|----|----|----|----|----|----|----|-----|-----|
| T1 | Pedro | P | - | - | - | - | - | - | - | - | - | - | - |
| T2 | Pedro | P | - | - | - | - | - | - | - | - | - | - | - |
| T3 | Pedro | P | - | - | - | - | - | - | - | - | - | - | - |
| T4 | Pedro | P | - | - | - | - | - | - | - | - | - | - | - |
| T5 | Pedro | P | - | - | - | - | - | - | - | - | - | - | - |
| T6 | Gabriel | - | P | - | - | - | - | - | - | - | - | - | - |
| T7 | Gabriel | - | P | - | - | - | - | - | - | - | - | - | - |
| T8 | Gabriel | - | P | - | - | - | - | - | - | - | - | - | - |
| T9 | Gabriel | - | P | - | - | - | - | - | - | - | - | - | - |
| T10 | Gabriel | - | P | - | - | - | - | - | - | - | - | - | - |
| T11 | Anna | P | - | P | - | - | - | - | - | - | - | - | - |
| T12 | Anna | - | - | P | - | - | - | - | - | - | - | - | - |
| T13 | Anna | - | - | P | - | - | - | - | - | - | - | - | - |
| T14 | Anna | P | - | P | - | - | - | - | - | - | - | - | - |
| T15 | Anna | - | - | P | - | - | - | - | - | - | - | - | - |
| T16 | Ana | P | - | - | P | - | - | - | - | - | - | - | - |
| T17 | Ana | - | - | - | P | - | - | - | - | - | - | - | - |
| T18 | Ana | - | - | - | P | - | - | - | - | - | - | - | - |
| T19 | Ana | - | - | - | P | - | - | - | - | - | - | - | - |
| T20 | Ana | P | - | - | P | - | - | - | - | - | - | - | - |
| T21 | Flavio | - | - | - | - | P | - | - | - | - | - | - | - |
| T22 | Flavio | - | - | - | - | P | - | - | - | - | - | - | - |
| T23 | Flavio | P | - | - | - | P | - | - | - | - | - | - | - |
| T24 | Flavio | - | - | - | - | P | - | - | - | - | - | - | - |
| T25 | Flavio | - | P | - | - | P | - | - | - | - | - | - | - |
| T26 | Jair | - | - | - | P | - | P | - | - | - | - | - | - |
| T27 | Jair | - | - | - | - | - | P | - | - | - | - | - | - |
| T28 | Jair | - | - | - | P | - | P | - | - | - | - | - | - |
| T29 | Jair | - | - | - | - | - | P | - | - | - | - | - | - |
| T30 | Jair | - | - | - | P | - | P | - | - | - | - | - | - |
| T31 | Derick | - | - | - | P | - | - | P | - | - | - | - | - |
| T32 | Derick | P | - | - | - | - | - | P | - | - | - | - | - |
| T33 | Derick | - | - | - | - | - | - | P | - | - | - | - | - |
| T34 | Derick | - | - | - | - | - | - | P | - | - | - | - | - |
| T35 | Derick | - | - | - | P | - | - | P | P | - | - | - | - |
| T36 | Leticia | P | - | - | P | - | - | - | P | - | - | - | - |
| T37 | Leticia | - | - | - | - | - | - | - | P | - | - | - | - |
| T38 | Leticia | - | - | - | P | - | - | - | P | - | - | - | - |
| T39 | Leticia | - | - | - | P | - | - | - | P | - | - | - | - |
| T40 | Leticia | P | - | - | - | - | - | - | P | - | - | - | - |
| T41 | Maria Sabrina | - | - | - | - | - | - | - | - | P | - | - | - |
| T42 | Maria Sabrina | - | - | - | - | - | - | - | - | P | - | - | - |
| T43 | Maria Sabrina | - | - | - | - | - | - | - | - | P | - | - | - |
| T44 | Maria Sabrina | - | - | - | - | - | - | - | - | P | - | - | - |
| T45 | Maria Sabrina | - | - | - | - | - | - | P | - | P | - | - | - |
| TF1 | Pedro | - | P | - | - | - | - | - | - | - | - | - | - |
| TF2 | Pedro | - | P | - | - | - | - | - | - | - | - | - | - |
| TF3 | Pedro | - | P | - | - | - | - | - | - | - | - | - | - |
| TF4 | Pedro | - | P | - | - | - | - | - | - | - | - | - | - |
| TF5 | Pedro | - | P | - | - | - | - | - | - | - | - | - | - |
| TF6 | Gabriel | - | - | - | P | - | - | - | - | - | - | - | - |
| TF7 | Gabriel | - | - | - | P | - | - | - | - | - | - | - | - |
| TF8 | Gabriel | - | - | - | P | - | - | - | P | - | - | - | - |
| TF9 | Gabriel | - | - | - | P | - | - | - | P | - | - | - | - |
| TF10 | Gabriel | - | - | - | P | - | P | P | - | - | - | - | - |
| TF11 | Anna | P | - | - | - | - | - | - | - | P | - | - | - |
| TF12 | Anna | - | - | - | - | - | - | - | - | P | - | - | - |
| TF13 | Anna | - | - | - | - | - | - | - | - | P | - | - | - |
| TF14 | Anna | P | - | P | - | - | - | - | - | - | - | - | - |
| TF15 | Anna | P | - | - | - | - | - | - | - | - | - | - | - |
| TF16 | Ana | - | - | - | P | - | - | - | P | P | - | - | - |
| TF17 | Ana | - | - | - | P | - | - | - | - | - | - | - | - |
| TF18 | Ana | - | - | - | P | - | - | - | - | - | - | - | - |
| TF19 | Ana | - | - | - | P | - | P | - | P | P | - | - | - |
| TF20 | Ana | - | - | - | P | - | - | - | - | - | - | - | - |
| TF21 | Flavio | P | - | P | - | - | - | - | P | P | - | - | - |
| TF22 | Flavio | P | - | - | P | - | - | - | - | - | - | - | - |
| TF23 | Flavio | P | - | - | - | - | - | - | - | - | - | - | - |
| TF24 | Flavio | P | - | - | - | - | - | - | - | - | - | - | - |
| TF25 | Flavio | P | - | - | - | - | - | - | - | - | - | - | - |
| TF26 | Jair | P | - | - | - | - | - | - | - | - | - | - | - |
| TF27 | Jair | - | - | - | P | - | - | P | P | - | - | - | - |
| TF28 | Jair | - | - | - | - | P | - | - | - | - | - | - | - |
| TF29 | Jair | P | - | - | - | P | - | - | - | - | - | - | - |
| TF30 | Jair | - | P | - | - | - | - | - | - | - | P | - | - |
| TF31 | Derick | - | - | - | P | - | P | - | - | - | - | - | - |
| TF32 | Derick | - | - | - | P | - | P | - | P | - | - | - | - |
| TF33 | Derick | - | - | - | P | - | - | P | - | - | - | - | - |
| TF34 | Derick | - | - | - | P | - | - | P | - | - | - | - | - |
| TF35 | Derick | - | - | - | P | - | - | - | P | - | - | - | - |
| TF36 | Leticia | - | P | - | - | - | - | - | - | - | - | - | - |
| TF37 | Leticia | - | - | - | - | - | - | - | - | - | - | P | - |
| TF38 | Leticia | P | - | - | - | - | - | - | - | - | - | - | P |
| TF39 | Leticia | P | - | P | - | - | - | - | - | - | - | - | - |
| TF40 | Leticia | - | - | - | P | - | - | - | - | - | - | - | - |
| TF41 | Maria Sabrina | P | - | - | - | - | - | - | - | - | - | - | - |
| TF42 | Maria Sabrina | - | - | - | - | - | - | P | - | P | - | - | - |
| TF43 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - |
| TF44 | Maria Sabrina | - | - | - | P | - | P | - | P | P | - | - | - |
| TF45 | Maria Sabrina | P | - | - | - | - | - | - | - | - | - | - | - |

---

## 5. Matriz de Rastreabilidade — Testes x Modos de Falha (F1 a F15)

| Teste | Responsável | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 |
|-------|-------------|----|----|----|----|----|----|----|----|----|----|-----|-----|-----|-----|-----|
| T1 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T2 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T3 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T4 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T5 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T6 | Gabriel | P | P | P | - | - | - | - | - | - | - | - | - | - | - | - |
| T7 | Gabriel | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T8 | Gabriel | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T9 | Gabriel | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| T10 | Gabriel | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| T11 | Anna | P | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T12 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T13 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T14 | Anna | P | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T15 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T16 | Ana | P | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| T17 | Ana | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| T18 | Ana | P | - | - | - | - | P | - | - | - | P | - | - | - | - | - |
| T19 | Ana | - | - | - | - | - | P | P | - | - | P | - | - | - | - | - |
| T20 | Ana | P | - | - | - | - | P | - | - | - | P | - | - | - | - | - |
| T21 | Flavio | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T22 | Flavio | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T23 | Flavio | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T24 | Flavio | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T25 | Flavio | P | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T26 | Jair | P | - | - | - | - | P | - | - | - | P | - | - | - | - | - |
| T27 | Jair | P | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| T28 | Jair | - | - | - | - | - | - | P | - | - | P | - | - | - | - | - |
| T29 | Jair | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| T30 | Jair | P | - | - | - | - | P | - | P | - | P | - | - | - | - | - |
| T31 | Derick | P | - | - | - | - | P | - | - | - | P | - | - | - | - | - |
| T32 | Derick | P | - | - | - | - | - | - | - | - | P | - | - | - | P | - |
| T33 | Derick | P | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| T34 | Derick | P | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| T35 | Derick | P | - | - | - | - | P | - | P | P | P | - | - | - | - | - |
| T36 | Leticia | P | - | - | - | - | P | - | P | P | P | - | - | - | - | - |
| T37 | Leticia | - | - | - | - | - | - | - | P | P | - | - | - | - | - | - |
| T38 | Leticia | - | - | - | - | - | - | P | - | P | - | - | - | - | - | - |
| T39 | Leticia | - | - | - | - | - | P | P | - | P | P | - | - | - | - | - |
| T40 | Leticia | P | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| T41 | Maria Sabrina | P | - | - | - | - | - | - | - | - | - | P | P | P | - | - |
| T42 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | P | P | - | - |
| T43 | Maria Sabrina | P | - | - | - | - | - | - | - | - | - | P | P | - | - | - |
| T44 | Maria Sabrina | P | - | - | - | - | - | - | - | - | P | - | P | - | - | - |
| T45 | Maria Sabrina | P | - | - | - | - | - | - | P | - | P | - | - | P | - | - |
| TF1 | Pedro | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF2 | Pedro | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF3 | Pedro | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| TF4 | Pedro | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| TF5 | Pedro | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - |
| TF6 | Gabriel | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| TF7 | Gabriel | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| TF8 | Gabriel | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - |
| TF9 | Gabriel | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| TF10 | Gabriel | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| TF11 | Anna | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| TF12 | Anna | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - |
| TF13 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - |
| TF14 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| TF15 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |
| TF16 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF17 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF18 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF19 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF20 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF21 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF22 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF23 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF24 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF25 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF26 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF27 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF28 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF29 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF30 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF31 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF32 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF33 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF34 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF35 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF36 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF37 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF38 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF39 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF40 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF41 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF42 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF43 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF44 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF45 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |

---

## 6. Matriz de Rastreabilidade — Testes x Modos de Falha (F16 a F30)

| Teste | Responsável | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25 | F26 | F27 | F28 | F29 | F30 |
|-------|-------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| T1 | Pedro | - | - | - | P | - | - | - | - | - | - | P | - | - | - | - |
| T2 | Pedro | - | - | - | P | - | - | - | - | - | - | P | - | - | - | - |
| T3 | Pedro | - | - | - | P | - | - | - | - | - | - | P | - | - | - | - |
| T4 | Pedro | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T5 | Pedro | - | - | - | P | - | - | - | - | - | - | P | - | - | - | - |
| T6 | Gabriel | P | P | P | P | P | - | - | - | - | - | - | - | - | - | - |
| T7 | Gabriel | P | P | P | P | P | - | - | - | - | - | - | - | - | - | - |
| T8 | Gabriel | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T9 | Gabriel | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T10 | Gabriel | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T11 | Anna | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| T12 | Anna | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T13 | Anna | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T14 | Anna | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| T15 | Anna | - | - | - | - | - | P | - | - | - | - | - | - | - | - | P |
| T16 | Ana | P | P | P | P | P | P | - | - | - | - | - | - | - | - | - |
| T17 | Ana | P | P | P | P | P | - | - | - | - | - | - | - | - | - | - |
| T18 | Ana | P | P | P | P | - | P | - | - | - | - | - | - | - | - | - |
| T19 | Ana | P | P | P | P | P | - | - | - | - | - | - | - | - | - | - |
| T20 | Ana | P | P | P | P | P | - | - | - | - | - | - | - | - | - | - |
| T21 | Flavio | - | - | - | - | - | P | P | - | - | - | - | - | P | P | - |
| T22 | Flavio | - | - | - | - | - | - | P | - | - | - | - | - | P | - | - |
| T23 | Flavio | - | - | - | - | - | P | - | P | - | - | - | - | P | P | - |
| T24 | Flavio | P | - | - | - | - | - | - | - | P | P | - | - | - | - | - |
| T25 | Flavio | P | - | - | - | - | - | P | - | P | P | - | - | - | - | - |
| T26 | Jair | - | - | - | P | - | P | P | - | - | - | - | - | - | - | - |
| T27 | Jair | - | - | - | P | - | P | - | - | - | - | - | - | - | - | - |
| T28 | Jair | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T29 | Jair | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T30 | Jair | - | - | - | P | - | P | P | - | - | - | - | - | - | - | - |
| T31 | Derick | - | - | - | P | - | P | P | - | - | - | - | P | - | - | - |
| T32 | Derick | - | - | - | P | - | P | - | P | - | - | - | - | - | P | - |
| T33 | Derick | - | - | - | P | - | P | - | - | - | - | - | - | - | - | - |
| T34 | Derick | - | - | - | P | - | P | - | - | - | - | - | - | - | - | - |
| T35 | Derick | P | - | - | P | - | P | P | - | - | - | - | P | - | - | - |
| T36 | Leticia | P | P | P | P | P | P | - | - | - | - | - | - | - | - | - |
| T37 | Leticia | P | P | P | P | P | - | - | - | - | - | - | - | - | - | - |
| T38 | Leticia | P | - | P | P | - | - | - | - | - | - | - | - | - | - | - |
| T39 | Leticia | P | - | P | P | - | - | - | - | - | - | - | - | - | - | - |
| T40 | Leticia | P | P | P | P | - | P | - | - | - | - | - | - | - | - | - |
| T41 | Maria Sabrina | P | P | - | P | P | P | - | - | P | P | - | - | - | - | - |
| T42 | Maria Sabrina | P | P | - | P | P | P | - | - | - | - | - | - | - | - | - |
| T43 | Maria Sabrina | P | P | - | P | P | P | - | - | P | P | - | - | - | - | - |
| T44 | Maria Sabrina | P | P | - | P | P | P | - | - | - | - | - | - | - | - | - |
| T45 | Maria Sabrina | - | - | - | - | - | P | - | - | - | - | - | P | - | - | - |
| TF1 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF2 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF3 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF4 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF5 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF6 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF7 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF8 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF9 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF10 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF11 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF12 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF13 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF14 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF15 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF16 | Ana | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF17 | Ana | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF18 | Ana | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| TF19 | Ana | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| TF20 | Ana | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - |
| TF21 | Flavio | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| TF22 | Flavio | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| TF23 | Flavio | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - |
| TF24 | Flavio | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| TF25 | Flavio | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| TF26 | Jair | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| TF27 | Jair | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - |
| TF28 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - |
| TF29 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| TF30 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |
| TF31 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF32 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF33 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF34 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF35 | Derick | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF36 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF37 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF38 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF39 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF40 | Leticia | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF41 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF42 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF43 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF44 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF45 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |

---

## 7. Matriz de Rastreabilidade — Testes x Modos de Falha (F31 a F45)

| Teste | Responsável | F31 | F32 | F33 | F34 | F35 | F36 | F37 | F38 | F39 | F40 | F41 | F42 | F43 | F44 | F45 |
|-------|-------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| T1 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T2 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T3 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T4 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T5 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T6 | Gabriel | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| T7 | Gabriel | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| T8 | Gabriel | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| T9 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T10 | Gabriel | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| T11 | Anna | - | - | - | - | - | P | - | - | P | - | - | - | - | - | - |
| T12 | Anna | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| T13 | Anna | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| T14 | Anna | - | - | - | - | - | P | - | - | P | - | - | - | - | - | - |
| T15 | Anna | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| T16 | Ana | - | - | - | - | P | - | - | - | - | P | - | - | - | P | - |
| T17 | Ana | - | - | - | - | - | - | - | - | - | P | - | - | - | P | - |
| T18 | Ana | - | - | - | - | P | - | - | - | - | P | - | - | - | P | - |
| T19 | Ana | - | - | - | - | - | - | - | - | - | P | - | - | - | P | - |
| T20 | Ana | - | - | - | - | P | - | - | - | - | P | - | - | - | P | - |
| T21 | Flavio | - | - | - | - | - | P | - | - | - | - | P | - | - | - | - |
| T22 | Flavio | - | - | - | - | - | P | - | - | - | - | P | - | - | - | - |
| T23 | Flavio | - | - | - | - | - | P | - | - | - | - | P | - | - | - | - |
| T24 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | P | - | P |
| T25 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | P | - | P |
| T26 | Jair | P | P | - | - | P | P | - | - | - | P | - | - | - | P | - |
| T27 | Jair | P | - | - | - | - | P | - | - | - | - | - | - | - | P | - |
| T28 | Jair | P | P | - | - | P | - | - | - | - | P | - | - | - | P | - |
| T29 | Jair | P | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T30 | Jair | P | P | - | - | P | P | - | - | - | P | - | - | - | P | - |
| T31 | Derick | P | - | P | P | P | P | - | - | - | P | - | - | - | P | - |
| T32 | Derick | - | - | P | P | - | P | - | - | - | - | P | - | - | - | - |
| T33 | Derick | - | - | P | P | - | P | - | - | - | - | - | - | - | - | - |
| T34 | Derick | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| T35 | Derick | P | P | - | - | P | P | - | - | - | P | - | - | - | P | - |
| T36 | Leticia | P | P | P | P | P | P | P | P | P | P | - | - | - | P | - |
| T37 | Leticia | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| T38 | Leticia | - | - | - | - | P | - | - | P | P | P | - | - | - | P | - |
| T39 | Leticia | P | - | P | - | P | P | - | P | P | P | - | - | - | P | - |
| T40 | Leticia | P | - | P | P | P | P | - | - | P | P | P | - | - | P | - |
| T41 | Maria Sabrina | - | - | - | - | - | P | - | - | - | - | P | P | P | - | - |
| T42 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | P | P | - | - |
| T43 | Maria Sabrina | - | - | - | - | - | P | - | - | - | - | P | - | P | - | - |
| T44 | Maria Sabrina | - | - | - | - | - | P | - | - | - | - | - | P | P | P | - |
| T45 | Maria Sabrina | - | - | P | - | - | P | - | - | - | - | - | P | - | - | - |
| TF1 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF2 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF3 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF4 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF5 | Pedro | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF6 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF7 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF8 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF9 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF10 | Gabriel | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF11 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF12 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF13 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF14 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF15 | Anna | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF16 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF17 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF18 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF19 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF20 | Ana | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF21 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF22 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF23 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF24 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF25 | Flavio | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF26 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF27 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF28 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF29 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF30 | Jair | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF31 | Derick | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF32 | Derick | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF33 | Derick | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| TF34 | Derick | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| TF35 | Derick | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - |
| TF36 | Leticia | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| TF37 | Leticia | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| TF38 | Leticia | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - |
| TF39 | Leticia | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| TF40 | Leticia | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| TF41 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| TF42 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - |
| TF43 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - |
| TF44 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| TF45 | Maria Sabrina | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |

---

## 8. Referencias

- CARPINETTI, Luiz Cesar Ribeiro. Gestão da qualidade. São Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software — Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.
