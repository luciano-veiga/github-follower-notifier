# GitHub Follower Notifier

Receba um e-mail quando alguém seguir ou deixar de seguir seu perfil no GitHub, **sem actions de terceiros e sem PAT**.

## Por que existe

A action popular para isso exige um token com escopo `repo`, que dá leitura e escrita em todos os seus repositórios. Este workflow usa apenas o `GITHUB_TOKEN` padrão (princípio do mínimo privilégio).

## Como funciona

1. Busca os seguidores públicos via API (`gh api`)
2. Compara com o snapshot anterior (`followers.txt`) usando `comm`
3. Envia e-mail (Python `smtplib`) só se houver mudança
4. Salva o novo snapshot por commit, depois do envio, para tentar de novo em caso de falha

## Instalação

1. Crie um repositório **privado** dedicado
2. Copie `workflow/follower-notifier.yml` para `.github/workflows/` nele
3. Cadastre os secrets: `MAIL_USERNAME`, `MAIL_PASSWORD` (senha de app), `TO_EMAIL`
4. Rode manualmente em Actions > Run workflow (a primeira execução só salva o snapshot)

## Notas de segurança

- Nenhum PAT, nenhuma action de terceiros (só `actions/checkout`)
- `permissions: contents: write` é o único privilégio extra, para salvar o snapshot
- Use senha de app no e-mail, nunca a senha principal
- Use um repo privado dedicado, sem outros secrets

## Licença

MIT
