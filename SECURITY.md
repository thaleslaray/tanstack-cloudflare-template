# Segurança

## Como reportar uma falha

Achou uma falha de segurança neste template? **Não abra uma issue pública.**
Use o formulário privado do GitHub, que só quem mantém o projeto lê:

[Reportar uma vulnerabilidade](https://github.com/thaleslaray/tanstack-cloudflare-template/security/advisories/new)

Conte o que acontece, como reproduzir e qual versão (commit) você testou. Nunca
inclua senhas, chaves ou dados de pessoas reais.

## O que conta como falha

- Entrar na conta de outra pessoa, ou ver e mudar dados dela.
- Contornar o login, a lista de e-mails liberados ou os limites de pedidos.
- Segredo, código de login ou dado pessoal aparecendo no log, na página ou no repositório.

## O que não conta

- A falta de CSP e os outros riscos aceitos, já explicados no [AGENTS.md](AGENTS.md).
- Falha que só existe num app criado a partir daqui, por mudança feita nele: avise quem cuida do app.
- Falha na própria Cloudflare ou em outro serviço: avise o serviço.

## O que recebe correção

Só a versão atual da branch `main`. Quem criou um app a partir do template
precisa trazer as correções para o próprio repositório.

## Criou seu app a partir daqui?

Troque o link acima pelo do seu repositório e ligue os recursos da aba
**Security** do GitHub (alertas do Dependabot, secret scanning, push protection
e reporte privado): essas configurações não vêm junto com o código.
