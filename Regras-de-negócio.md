# Regras

RdN1 - Cada workspace deve possuir exatamente um administrador responsável.

RdN2 - Cada workspace deve possuir exatamente um sujeito acompanhado.

RdN3 - Um usuário pode participar de múltiplos workspaces utilizando a mesma conta.

RdN4 - O sujeito acompanhado é representado como um membro do workspace com a flag "is_subject".

RdN5 - Registros de diário excluídos não devem ser removidos fisicamente do banco de dados, devendo receber o status "deleted" e registrar o timestamp da exclusão.

RdN6 - Apenas administradores possuem fluxo de recuperação de senha via e-mail.

RdN7 - Membros comuns têm suas senhas redefinidas pelo administrador do workspace.

RdN8 - O acesso a um workspace ocorre por meio de código de convite multiuso com prazo de expiração.

RdN9 - Ações sensíveis realizadas no sistema devem ser registradas para fins de rastreabilidade.

RdN10 - O sistema deve permitir a exclusão completa dos dados de um usuário mediante solicitação, conforme previsto na LGPD.

_todo (jay): texto placeholder gerado por IA_