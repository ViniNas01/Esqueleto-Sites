# Guia: Repetindo a Estrutura do ImpermeaTech em Projeto Novo

Método usado aqui: **cada passo tem o "por quê" antes do comando**. Você não vai decorar comandos soltos — vai entender o que cada peça faz, e o comando vira só a "tradução" disso pro terminal. Se um dia esquecer o comando, você lembra o conceito e consegue procurar/deduzir.

---

## Etapa 1 — Criar o projeto base com Vite

**Por quê:** Vite é a ferramenta que serve seu site localmente enquanto você trabalha (com atualização instantânea no navegador) e depois "empacota" tudo pra produção. É o motor do projeto.

```bash
npm create vite@latest nome-do-projeto
```

Quando ele perguntar o *framework*, escolha **Vanilla** (você não usa React/Vue nesse tipo de site institucional) e a linguagem **JavaScript**.

```bash
cd nome-do-projeto
npm install
```

**Checkpoint:** rode `npm run dev` — se abrir uma página no navegador (geralmente `localhost:5173`), a base está funcionando.

---

## Etapa 2 — Instalar as dependências (as mesmas do ImpermeaTech)

**Por quê:** aqui entra a diferença entre duas "gavetas" do `package.json`:
- **`dependencies`** → código que vai *dentro* do site publicado (Bootstrap, fontes, ícones). Sem isso, o site quebra pro visitante.
- **`devDependencies`** → ferramentas que só você usa *durante o desenvolvimento* (o Sass, por exemplo, transforma `.scss` em `.css` antes de publicar — o visitante nunca vê Sass rodando).

Instale as de produção:
```bash
npm install bootstrap bootstrap-icons @popperjs/core @fontsource/inter @fontsource/montserrat @fontsource/poppins @fontsource/roboto
```

Instale as de desenvolvimento (repare no `-D`):
```bash
npm install -D sass
```

**Checkpoint:** abra o `package.json` — deve aparecer uma lista em `dependencies` e outra separada em `devDependencies`, igual no ImpermeaTech.

> Dica de aprendizado: você só precisa instalar as fontes (`@fontsource/...`) que realmente vai usar no projeto. As 4 do ImpermeaTech foram escolha daquele projeto, não uma regra fixa.

---

## Etapa 3 — Organizar as pastas de estilo (SCSS)

**Por quê:** em vez de um arquivo CSS gigante e bagunçado, o Sass permite dividir o estilo em arquivos pequenos por responsabilidade, e um arquivo "maestro" que importa todos na ordem certa.

Crie essa estrutura dentro de `src/`:

```
src/
└── scss/
    ├── abstracts/
    │   ├── _variables.scss   → cores, fontes, espaçamentos (as "regras do jogo")
    │   └── _mixins.scss      → trechos de CSS reutilizáveis
    ├── base/
    │   └── _typography.scss  → estilo geral de texto/títulos
    ├── components/
    │   ├── _navbar.scss
    │   ├── _cards.scss
    │   └── _whatsapp.scss    → (um arquivo por "peça" visual do site)
    └── custom.scss           → o arquivo maestro
```

O `custom.scss` só importa os outros, nesta ordem (importa MUITO manter essa ordem):

```scss
@import "abstracts/variables";
@import "abstracts/mixins";
@import "bootstrap/scss/bootstrap";
@import "base/typography";
@import "components/navbar";
@import "components/cards";
@import "components/whatsapp";
```

**Por que essa ordem importa:** variáveis e mixins primeiro (são as "regras"), depois o Bootstrap (que usa essas regras pra se customizar), depois seus componentes (que podem sobrescrever o Bootstrap por vir depois dele).

---

## Etapa 4 — Conectar o SCSS ao projeto

**Por quê:** o Vite precisa saber que existe SCSS pra processar, e o navegador precisa carregar esse CSS final. Isso acontece dentro do `src/main.js`, o "ponto de entrada" do JavaScript do site.

No `src/main.js`, no topo do arquivo:
```js
import '@fontsource/poppins/400.css';
import '@fontsource/poppins/600.css';
// ... (um import por peso de fonte que for usar)
import './scss/custom.scss';
import 'bootstrap-icons/font/bootstrap-icons.css';

import { Collapse } from 'bootstrap'; // só importe os componentes JS do Bootstrap que for usar
```

**Checkpoint:** com `npm run dev` rodando, se você mudar uma cor no `_variables.scss` e salvar, a página deve atualizar sozinha no navegador.

---

## Etapa 5 — Configurar o `vite.config.js`

**Por quê:** o Bootstrap ainda usa uma sintaxe mais antiga do Sass, o que gera avisos (warnings) no terminal. Esse arquivo silencia esses avisos sem afetar o funcionamento — é só limpeza visual do terminal.

Crie `vite.config.js` na raiz do projeto:
```js
import { defineConfig } from 'vite';

export default defineConfig({
  css: {
    preprocessorOptions: {
      scss: {
        silenceDeprecations: ['import', 'global-builtin', 'color-functions', 'if-function'],
        quietDeps: true,
      },
    },
  },
});
```

---

## Etapa 6 — Preparar o Git (antes de subir pro GitHub)

**Por quê:** o Git rastreia o histórico do código. Mas tem pastas que NUNCA devem ir pro repositório — `node_modules` (é gigante e é reconstruída pelo `npm install`) e `dist` (é gerada automaticamente no build).

Crie um `.gitignore` na raiz:
```
# Logs
logs
*.log
npm-debug.log*

node_modules
dist
dist-ssr
*.local

# Editor
.vscode/*
!.vscode/extensions.json
.idea
.DS_Store

.env
```

Agora inicialize o repositório:
```bash
git init
git add .
git commit -m "feat: setup inicial do projeto"
```

**Checkpoint:** rode `git status` — `node_modules` e `dist` **não** devem aparecer na lista de arquivos rastreados.

---

## Etapa 7 — Subir pro GitHub

**Por quê:** o GitHub guarda seu código na nuvem e é a ponte que a Vercel usa pra saber quando fazer um novo deploy (toda vez que você dá `push`, a Vercel percebe e publica sozinha).

1. Crie um repositório vazio no GitHub (sem README, sem `.gitignore` — você já tem o seu).
2. Conecte seu projeto local a ele:
```bash
git remote add origin https://github.com/SEU-USUARIO/nome-do-projeto.git
git branch -M main
git push -u origin main
```

**Checkpoint:** atualize a página do repositório no GitHub — os arquivos devem aparecer lá (sem `node_modules`).

---

## Etapa 8 — Deploy na Vercel

**Por quê:** a Vercel builda (`npm run build`) e publica seu site automaticamente, sem você mexer em servidor.

1. Entre em vercel.com e faça login com sua conta GitHub.
2. Clique em **"Add New Project"** e selecione o repositório que você acabou de subir.
3. A Vercel detecta que é um projeto Vite automaticamente. Confirme:
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Clique em **Deploy**.

**Checkpoint:** ao final, a Vercel te dá uma URL tipo `nome-do-projeto.vercel.app` já no ar.

---

## Etapa 9 (opcional) — Domínio próprio

Se você comprou o domínio na Hostinger (como foi com `impermeatech.com`):
1. No painel da Vercel, vá em **Settings → Domains** e adicione seu domínio.
2. A Vercel mostra os registros DNS que precisam ser criados (geralmente um tipo `A` e um `CNAME`).
3. Copie esses registros pro painel de DNS da Hostinger.
4. Aguarde a propagação (pode levar de minutos a algumas horas).

---

## Resumo do fluxo (pra fixar)

```
npm create vite  →  npm install (deps)  →  organizar SCSS
     →  git init + .gitignore  →  push no GitHub  →  conectar na Vercel  →  domínio
```

A cada mudança futura no código, o fluxo do dia a dia fica só:
```bash
git add .
git commit -m "descrição da mudança"
git push
```
A Vercel republica sozinha em segundos.
