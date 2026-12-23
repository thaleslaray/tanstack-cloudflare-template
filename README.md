<div align="center">

<img src="docs/banner.svg" alt="tanstack-cloudflare-template: um app completo em um único Cloudflare Worker. O navegador fala com o Worker, que serve a landing, o login, a área logada e o blog, e usa o banco D1, os arquivos no R2 e um provedor de e-mail." width="100%">

**Um app completo, com login, banco de dados e área logada, rodando em um único Cloudflare Worker: clone, troque os textos e publique.**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)](CHANGELOG.md)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-f38020)](https://developers.cloudflare.com/workers/)
[![TanStack Start](https://img.shields.io/badge/TanStack-Start-0f766e)](https://tanstack.com/start)
[![Node](https://img.shields.io/badge/node-%E2%89%A522.12-339933)](https://nodejs.org)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

</div>

<details>
<summary>Sumário</summary>

- [Por que usar](#por-que-usar)
- [Antes de publicar](#antes-de-publicar)
- [Instalação](#instalação)
- [Uso](#uso)
- [Três jeitos de rodar](#três-jeitos-de-rodar)
- [Como é testado](#como-é-testado)
- [O que vem na caixa](#o-que-vem-na-caixa)
- [Publicar](#publicar)
- [Quanto custa](#quanto-custa)
- [Onde mudar o quê](#onde-mudar-o-quê)
- [Comandos](#comandos)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Limites conhecidos](#limites-conhecidos)
- [Contribuindo](#contribuindo)

</details>

## Por que usar

Todo app novo começa com as mesmas semanas de trabalho: login, banco, e-mail, área logada, tela de conta, página
de venda. Aqui isso já vem pronto e testado, em português, e você começa direto pelo que o seu produto tem de diferente.

- **Tudo num lugar só:** landing, login por código, área logada, blog e tarefas agendadas no mesmo Worker, sem servidor para cuidar.
- **Feito para trabalhar com o Claude Code:** comandos prontos para instalar, criar telas e publicar, e regras do projeto que viram teste.
- **Conta de usuário levada a sério:** baixar os próprios dados, encerrar a conta com prazo para voltar atrás e registro de quem fez o quê.

## Antes de publicar

> [!WARNING]
> - **Sem provedor de e-mail, ninguém entra no app publicado.** O login manda um código por e-mail; no seu computador ele aparece no terminal, mas na internet o app recusa o pedido até você configurar o envio (por exemplo, o Resend).
> - **O cadastro vem aberto:** qualquer pessoa com e-mail cria conta. Para liberar só uma lista, mude `accessMode` em `src/config/app.ts`.
> - **Com o botão Deploy to Cloudflare, todo push na `main` publica o app**, inclusive atualizações automáticas que você mesclar.

## Instalação

### Instalar com um prompt

Abra o **Claude Desktop** na aba **Code** (ou o Claude Code no terminal), cole o texto abaixo e envie:

```text
Instale o tanstack-cloudflare-template seguindo o guia
https://raw.githubusercontent.com/thaleslaray/tanstack-cloudflare-template/main/INSTALL.md
Leia o guia inteiro antes de rodar qualquer comando e me diga o que vai fazer.
```

> [!NOTE]
> Precisa de Node 22.12 ou mais novo e git. Conta na Cloudflare, só para publicar.

### Instalação manual

1. Baixe o projeto e as dependências:

   ```bash
   git clone https://github.com/thaleslaray/tanstack-cloudflare-template.git meu-app && cd meu-app && npm install
   ```

2. Rode `cp .dev.vars.example .dev.vars` e cole um segredo na linha `BETTER_AUTH_SECRET=`. Para gerar um:

   ```bash
   node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
   ```

3. Crie as tabelas e ligue o app em http://localhost:3000:

   ```bash
   npm run db:migrate:local && npm run dev
   ```

Para entrar, abra `/login` e peça um código. Ele aparece no terminal do `npm run dev`:

```text
[auth] código de login para voce@example.com: 123456
```

## Uso

Com a pasta aberta no Claude Code, peça em linguagem normal:

```text
/tela cria uma tela de fornecedores com nome, telefone e situação
```

```text
Troca o nome do app para Agenda Fácil e reescreve a landing para donos de salão.
```

```text
/google-oauth liga o login com Google
```

```text
/deploy publica o app na minha conta da Cloudflare
```

Sem o Claude Code também funciona: veja [Onde mudar o quê](#onde-mudar-o-quê).

## Três jeitos de rodar

| | No seu computador | Botão Deploy | Wrangler (ou `/deploy`) |
|---|---|---|---|
| Roda onde | Só na sua máquina | Na sua conta Cloudflare | Na sua conta Cloudflare |
| Melhor para | Criar e testar | Ver no ar sem usar o terminal | Produto de verdade |
| Publica quando | Nunca | A cada push na `main` | Quando você manda |
| Escolhe onde o banco fica | Não se aplica | Não | Sim |
| Precisa de | Node e git | Contas na Cloudflare e no GitHub ou GitLab | Node, git e conta na Cloudflare |

## Como é testado

| Teste | O que prova |
|---|---|
| Testes de unidade (`npm run test`) | Login, limites, encerramento de conta e as regras de código do `AGENTS.md` |
| Testes no navegador (`npm run e2e`) | Entrar por código, trocar a foto, baixar os dados, encerrar a conta e os cabeçalhos de segurança |
| Partida a frio (`npm run test:cold`) | O servidor continua respondendo depois de um primeiro pedido abandonado |
| Build e simulação de deploy | O pacote que iria para a Cloudflare é válido |
| Busca de segredos (gitleaks) | Nenhuma chave ou senha no histórico do git |

O GitHub roda tudo isso a cada mudança, menos os testes no navegador, que rodam toda segunda-feira ou à mão. Ele
**nunca publica** o app. Os testes no navegador ficam em [`e2e/`](e2e/); os de unidade, ao lado do código em `src/`.

## O que vem na caixa

| Parte | O que é |
|---|---|
| Base | TanStack Start (React 19), Router e Query, no Cloudflare Workers |
| Banco | Cloudflare D1 (SQLite) com Drizzle e migrações |
| Login | Better Auth: código de 6 dígitos por e-mail; Google, GitHub e senha são opcionais |
| Área logada | `/app`: painel, tela de clientes de exemplo e configurações da conta |
| Conta | Foto, baixar meus dados e encerramento em duas fases (apagada depois de 7 dias) |
| E-mail | Resend, Cloudflare Email Service ou o terminal, no seu computador |
| Arquivos | Cloudflare R2, usado na foto de perfil |
| Conteúdo | Blog, docs, termos e privacidade em MDX |
| Visual | Tailwind v4 e shadcn/ui, 13 blocos de landing (`/blocos`), peças de tela (`/estilo`) e quatro temas em claro e escuro |
| Proteções | Limite de pedidos, cabeçalhos de segurança, auditoria e limpeza diária |

As demonstrações em `/demo/*` só existem no `npm run dev`.

## Publicar

### Pelo botão

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/thaleslaray/tanstack-cloudflare-template)

Ele copia o repositório para a sua conta do GitHub ou GitLab, cria o Worker, o banco e o bucket, e publica. Na tela
de configuração, use:

- **Build command:** `npm run build`
- **Deploy command:** `npx wrangler deploy && npx wrangler d1 migrations apply DB --remote` (não use `npm run deploy`: o banco só existe depois do primeiro deploy, então a migração vai por último)
- **Segredos:** `BETTER_AUTH_SECRET`, `RESEND_API_KEY` e `EMAIL_FROM`

Quando o endereço do app aparecer, faça mais duas coisas: grave-o como o segredo `BETTER_AUTH_URL` e troque `url` em
`src/config/app.ts` por ele.

### Pelo Wrangler

O jeito mais seguro é pedir `/deploy` no Claude Code, que confere cada etapa. À mão:

1. Troque `url` em `src/config/app.ts` pelo endereço público e rode `npx wrangler login`.
2. Crie o banco perto do Worker com `npx wrangler d1 create tanstack-cloudflare-template-db --location enam` e grave o `database_id` no `wrangler.jsonc`. O lugar do banco não muda depois.
3. Crie o `.prod.vars` com `BETTER_AUTH_SECRET` (novo, diferente do local), `BETTER_AUTH_URL`, `RESEND_API_KEY` e `EMAIL_FROM`.
4. Rode `npm run db:migrate:remote` e depois `npm run build && npx wrangler deploy --secrets-file .prod.vars`.

Sem domínio próprio, o endereço só aparece no fim do primeiro deploy: grave-o logo em seguida com
`npx wrangler secret put BETTER_AUTH_URL`. Nas próximas vezes, basta `npm run deploy`.

O guia completo, com domínio próprio, região do banco e medição de velocidade, está na
[skill de deploy](.claude/skills/deploy/SKILL.md). Os números medidos estão em [`load/README.md`](load/README.md).

## Quanto custa

O template é gratuito. No seu computador, nada é cobrado. Publicado, ele usa Workers, D1, R2 e Durable Objects, que
têm uso gratuito com limites; o R2 pede que você ative a assinatura dele na Cloudflare, e o que passar da cota é
cobrado. O envio de e-mail segue o plano do seu provedor. Confira os preços do
[Workers](https://developers.cloudflare.com/workers/platform/pricing/) e do
[R2](https://developers.cloudflare.com/r2/pricing/) antes de publicar.

## Onde mudar o quê

| Quero mudar | Arquivo |
|---|---|
| Nome, descrição, endereço público, e-mail de suporte e quem pode entrar | `src/config/app.ts` |
| Textos e blocos da landing | `src/content/landing.ts` |
| Tema e cores | `src/config/themes.ts` e `src/styles.css` |
| Tabelas do banco | `src/db/schema.ts`, depois `npm run db:generate` e `npm run db:migrate:local` |
| Telas da área logada | `src/routes/_app/app/` e o menu em `src/components/app-sidebar.tsx` |
| Blog, docs, termos e privacidade | `content/` |
| Recursos da Cloudflare e tarefas agendadas | `wrangler.jsonc` |

## Comandos

| Comando | O que faz |
|---|---|
| `npm run dev` | Liga o app no seu computador, com banco e arquivos simulados |
| `npm run build` / `npm run preview` | Gera a versão de produção / gera e abre localmente |
| `npm run deploy` | Migra o banco remoto, gera a versão de produção e publica |
| `npm run db:generate` | Cria a migração depois de mudar uma tabela |
| `npm run db:migrate:local` / `:remote` | Aplica as migrações no banco local / no publicado |
| `npm run check` / `npm run check:fix` | Confere / corrige o estilo do código |
| `npm run typecheck` | Regenera os tipos da Cloudflare e confere os tipos |
| `npm run test` / `test:cold` / `e2e` | Roda os [testes](#como-é-testado) |
| `npm run load` | Teste de carga. Gasta a cota da sua conta: leia [`load/README.md`](load/README.md) antes |

O `npm run e2e` precisa da porta 3000 livre e, na primeira vez, de `npx playwright install chromium`.

## Estrutura do repositório

```text
src/routes/          as páginas: cada arquivo vira um endereço
src/components/      as peças de tela e os blocos da landing
src/lib/             login, e-mail, conta, limites e tarefas agendadas
src/db/              as tabelas do banco
src/content/         os textos da landing
content/             blog, docs, termos e privacidade
drizzle/             as migrações do banco
e2e/                 os testes no navegador
load/                o teste de carga
docs/                o diagrama deste README
.claude/skills/      os comandos /setup, /tela, /google-oauth e /deploy
wrangler.jsonc       a configuração da Cloudflare
AGENTS.md            as regras do projeto para o agente de código
DESIGN.md            a aparência: cores, tipografia e peças
INSTALL.md           guia que o agente segue no "Instalar com um prompt"
```

## Limites conhecidos

- **Só em português do Brasil.** Não há estrutura para vários idiomas.
- **O banco não fica no Brasil.** O D1 não tem região na América do Sul; o template vem ajustado para a costa leste dos EUA. Para público fora das Américas, mude a região do banco e a do Worker juntas.
- **Sem CSP** (a proteção do navegador contra scripts injetados), de propósito: o TanStack usa scripts dentro da página.
- **Conta encerrada só volta à mão.** Dentro dos 7 dias, quem administra precisa desfazer direto no banco.
- **Usa o Wrangler e o plugin v1 da Cloudflare,** não o `cf` novo. A linha v1 segue mantida; misturar as duas quebra o deploy. O motivo está [neste post](content/blog/por-que-wrangler-hoje-e-cf-depois.mdx).

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças estão em [CHANGELOG.md](CHANGELOG.md). Para avisar de uma falha de segurança, veja [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE), Thales Laray.
