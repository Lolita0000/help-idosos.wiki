**RdN1** — Cada workspace deve possuir exatamente um administrador responsável. Ao criar um workspace, o usuário criador assume automaticamente o papel de administrador.

**RdN2** — Cada workspace deve possuir exatamente um sujeito acompanhado. O sujeito é representado como um membro do workspace com a flag `is_subject` ativa, podendo ser o próprio administrador ou outro membro.

**RdN3** — Um usuário pode participar de múltiplos workspaces com a mesma conta, assumindo papéis diferentes em cada um. Por exemplo, pode ser administrador no workspace de um familiar e membro em outro.

**RdN4** — O acesso a um workspace só é possível mediante convite. O ingresso ocorre por meio de um código de convite multiuso gerado pelo administrador, com prazo de expiração de 1 hora definido no momento da geração.

**RdN5** — Um código de convite expirado após 1 hora não pode ser utilizado para ingresso. O administrador deve gerar um novo código para liberar o acesso.

**RdN6** — Registros de diário excluídos não são removidos fisicamente do banco de dados. A exclusão é lógica: o registro recebe o status `deleted` e tem o timestamp da exclusão registrado. 

**RdN7** — Somente o autor do registro ou o administrador do workspace podem excluir uma entrada do diário.

**RdN8** — Somente o autor do registro pode excluir uma entrada do diário.

**RdN9** — A edição de um registro substitui o conteúdo anterior sem manter histórico de versões. O registro passa a ter o status `edited` com o timestamp da última alteração.

**RdN10** — Apenas administradores possuem fluxo de recuperação de senha via e-mail. Membros comuns e cuidadores têm suas senhas redefinidas pelo administrador do workspace.

**RdN11** — Toda ação sensível realizada no sistema como exclusão e alteração de registros e remoção de membros deve ser registrada na tabela de auditoria com identificação do usuário, entidade afetada e timestamp.

**RdN12** — O usuário acessa as configurações da sua conta e clica no botão de exclusão permanente. O sistema remove todos os dados vinculados ao usuário de forma irreversível e exibe uma confirmação de que a exclusão foi concluída.

**RdN13** — Ao deletar um workspace ou quando o administrador sai, todos os dados associados ao workspace são removidos permanentemente.