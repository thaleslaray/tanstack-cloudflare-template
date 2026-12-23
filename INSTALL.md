# Guia de instalação para o agente

Este arquivo é para o **agente de código** (Claude Code ou a aba Code do Claude Desktop) baixar o tanstack-cloudflare-template e deixá-lo rodando no computador da pessoa. Ele usa a versão atual da branch `main`. Se você é uma pessoa, a [instalação manual do README](https://github.com/thaleslaray/tanstack-cloudflare-template/blob/main/README.md#instalação-manual) é mais simples.

Nada aqui publica na internet nem precisa de conta na Cloudflare.

## Regras (valem do começo ao fim)

1. **Antes do primeiro comando**, pergunte o nome do app, mande à pessoa esta mensagem (com o caminho completo no lugar de `PASTA`) e espere ela dizer que pode:
   > Vou baixar o modelo em `PASTA`, instalar as dependências dele e ligar o app só no seu computador. Nada vai para a internet. Posso começar?
2. **Pare e pergunte** quando um comando pedir senha, `sudo` ou login, quando a pasta já existir ou quando um comando falhar.
3. **Não use `sudo`** e não instale programas (Node, git) sem a pessoa dizer que sim.
4. Baixe **só** do endereço deste guia.
5. **Nunca mostre o conteúdo do `.dev.vars`** na conversa: ele guarda o segredo do login.
6. **Não publique.** Publicar é outro pedido (`/deploy`), com o sim da pessoa.
7. Fale com a pessoa em português do Brasil, em frases curtas e sem jargão.

## O que este guia escreve

| Caminho | O que é |
|---|---|
| `PASTA` | O projeto, com as dependências em `node_modules/` |
| `PASTA/.dev.vars` | O segredo do login local. Não vai para o git |
| `PASTA/.wrangler/state/` | O banco de dados local |

## Passo 1: conferir o computador

```bash
node -v
git --version
```

Precisa de Node **22.12 ou mais novo**. Se faltar algum dos dois, diga à pessoa e pare.

## Passo 2: baixar e instalar

Troque `PASTA` pelo caminho combinado.

```bash
git clone https://github.com/thaleslaray/tanstack-cloudflare-template.git "PASTA"
cd "PASTA"
git remote rename origin modelo
npm install
```

O `git remote rename` deixa o nome `origin` livre para o repositório da pessoa. Avisos de `peer dependency` do npm podem ser ignorados; só erro importa.

## Passo 3: criar o segredo e o banco local

Dentro da pasta do projeto. O primeiro comando não faz nada se o `.dev.vars` já existir, e não mostra o segredo.

```bash
node -e "const f=require('fs');if(!f.existsSync('.dev.vars')){const s=require('crypto').randomBytes(32).toString('base64');f.writeFileSync('.dev.vars',f.readFileSync('.dev.vars.example','utf8').replace(/^BETTER_AUTH_SECRET=.*/m,'BETTER_AUTH_SECRET='+s))}"
npm run db:migrate:local
```

Se o `db:migrate:local` pedir confirmação, pode aceitar: ele só mexe no banco deste computador.

## Passo 4: ligar e conferir

Deixe este comando rodando em segundo plano:

```bash
npm run dev
```

Se a porta 3000 estiver ocupada, use `npx vite dev --port 3001` e troque a porta nos endereços abaixo. Não feche o programa que está usando a porta.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000/login   # esperado: 200
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000/app     # esperado: 307 (manda para o login)
```

Resultado diferente? Leia o que apareceu no `npm run dev`, diga à pessoa o que houve e pare.

## Passo 5: dizer à pessoa o que fazer agora

> Pronto, o app está rodando no seu computador. Abra http://localhost:3000/login, digite um e-mail qualquer e me avise: o código de entrada aparece aqui no terminal e eu te passo.
>
> Depois, abra a pasta do projeto no Claude Code e peça o que quiser mudar. Por exemplo: "troca o nome do app" ou "/tela cria uma tela de fornecedores". Quando quiser colocar no ar, peça "/deploy".
