# GitHub Follower Notifier

Seja avisado quando alguém seguir ou deixar de seguir seu perfil no GitHub, **sem actions de terceiros, sem PAT e sem nenhum segredo cadastrado**.

## Por que existe

A action popular para isso exige um token com escopo `repo`, que dá leitura e escrita em todos os seus repositórios. Este workflow usa apenas o `GITHUB_TOKEN` padrão (princípio do mínimo privilégio) e avisa pela própria notificação do GitHub, sem SMTP nem senha de app.

## Como funciona

1. Busca os seguidores públicos via API (`gh api`)
2. Compara com o snapshot anterior (`followers.txt`) usando `comm`
3. Se houver mudança, abre uma issue no repositório mencionando você (`@seu-usuario`), e o GitHub envia a notificação para o e-mail da sua conta
4. Salva o novo snapshot por commit, depois do aviso, para tentar de novo em caso de falha

Os seguidores aparecem na issue como links, sem `@`, para não notificar ninguém por engano.

## Instalação

1. Crie um repositório **privado** dedicado
2. Copie `workflow/follower-notifier.yml` para `.github/workflows/` nele
3. Em Actions > Run workflow, rode manualmente uma vez (a primeira execução só salva o snapshot, sem issue)
4. Em github.com/settings/notifications, deixe o e-mail ativo para "Participating, @mentions and custom"

Pronto. Depois disso roda sozinho todo dia às 08:00 (Brasília) e só abre issue quando há mudança. Para mudar o horário, edite o `cron` (em UTC).

## Notas de segurança

- Nenhum PAT, nenhum secret, nenhuma action de terceiros (só `actions/checkout`)
- Permissões do workflow: `contents: write` (snapshot) e `issues: write` (aviso)
- Use um repo privado dedicado, sem outros secrets
- A lista de seguidores é dado público, mas o repo privado evita expor o histórico

## Licença

MIT
