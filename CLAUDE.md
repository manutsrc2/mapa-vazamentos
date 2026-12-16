# Mapa de Vazamentos – SRC2

Mapa interativo de vazamentos da planta SRC2. Uma página só (`index.html`), hospedada no GitHub Pages, com os dados compartilhados em tempo real pelo Firebase. O que um usuário marca aparece para os outros em cerca de 1 segundo.

- Site: https://manutsrc2.github.io/mapa-vazamentos/
- Repositório: https://github.com/manutsrc2/mapa-vazamentos (branch `main`; o Pages publica a raiz)
- Firebase: projeto `mapa-vazamentos-manutsrc2` (console.firebase.google.com)
- Conta dona de tudo: o Google `manutsrc2@gmail.com` e o GitHub `manutsrc2`

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O site inteiro: HTML, CSS e JS, sem build. Carrega o Firebase JS SDK 13.5.1 pela CDN `gstatic`. |
| `firestore.rules` | Cópia das regras de segurança do Firestore. **Quem vale é o que está no console**: ao mudar aqui, cole e publique lá também. |
| `CLAUDE.md` | Este resumo. |

## Como funciona

- **Login**: Firebase Auth por e-mail/senha. O usuário digita só o nome (`MANUTSRC2`), e o site monta o e-mail `manutsrc2@mapa-src2.app` (função `EMAIL()` no `index.html`). Não há registro nem "esqueci a senha" na tela: as contas são criadas pelo console.
- **Perfis** (constante `PAPEIS` no `index.html`):
  - `MANUTSRC2` = manutenção (`pcm`). Edita tudo: pontos, layout, importação de planilha SAP, ocultar e sanar.
  - `PRODUSRC2` = produção (`pro`). Sinaliza vazamentos e edita só os pontos que ela mesma criou.
- **Dados** no Firestore:
  - `pontos/{id}`: um documento por ponto, `{ autor, j }`, onde `j` é o ponto em JSON.
  - `dados/{layout|sap|ocultos|sanadas}`: um documento por lista, `{ j }`.
  - O site escuta as duas coleções com `onSnapshot` (função `ouvir()`) e grava só o que mudou (`salvar()`).
- **Regras** (`firestore.rules`): só os e-mails das duas contas leem ou gravam. Produção só cria, altera e apaga pontos em que `autor` é ela. `dados/` só a manutenção grava.
- `HIST` no `index.html` tem 10 ordens SAP PM02 embutidas, com nomes de responsáveis. O repositório e o site são **públicos**: qualquer pessoa com o link vê esse conteúdo.

## Contas do site

| Usuário no site | E-mail no Firebase Auth | Perfil |
|---|---|---|
| `MANUTSRC2` | `manutsrc2@mapa-src2.app` | Manutenção |
| `PRODUSRC2` | `produsrc2@mapa-src2.app` | Produção |

As senhas **não** ficam neste arquivo, porque o repositório é público. Peça ao responsável da manutenção.

Para criar ou recriar uma conta: no console, vá em Authentication, depois Usuários, depois Adicionar usuário. Confira o e-mail letra por letra: uma conta já foi criada como `@mapa-src2.ap`, sem o último "p", e o login falhou sem mostrar o motivo.

## Tarefas comuns

**Publicar uma mudança no site**
```
git add index.html
git commit -m "..."
git push
```
O GitHub Pages atualiza em 1 a 2 minutos.

**Adicionar outro usuário**
1. Crie a conta em Authentication, com o e-mail `nome@mapa-src2.app`.
2. Acrescente o nome em `PAPEIS` no `index.html` (`pcm` ou `pro`).
3. Acrescente o e-mail na lista `liberado()` do `firestore.rules`. Se o perfil for `pcm`, ajuste também `pcm()`.
4. Publique as regras no console (Firestore, Regras, Publicar) e faça push do site.

**Nova hospedagem ou cópia do site** (outro repositório ou outro projeto Firebase)
1. Crie um projeto no Firebase, ative Authentication com e-mail/senha e crie o Firestore no modo de produção, na região `southamerica-east1`.
2. Registre um app Web e copie o `firebaseConfig` para a constante `FIREBASE` no `index.html`. Esses valores não são secretos: quem protege os dados são as regras.
3. Publique o `firestore.rules` no console e crie as contas.
4. Crie o repositório no GitHub, faça push de `index.html`, e ative Settings, Pages, Deploy from a branch, `main`, `/ (root)`.
5. A URL fica `https://<usuario>.github.io/<repo>/`.

## Testar localmente

Abrir como `file://` não funciona: o Firebase e o `import()` precisam de http. Use:
```
python -m http.server 8765 --bind 127.0.0.1
```
e abra `http://localhost:8765/`. Para ver o tempo real, abra duas abas em origens diferentes (`localhost` e `127.0.0.1`), cada uma com um usuário.

## Cuidados

- Não coloque senhas no repositório.
- Ao aceitar termos (Firebase, Google Analytics) ou criar contas e senhas, é a pessoa dona da conta que faz.
- O plano Firebase é o gratuito (Spark): sem Cloud Functions, então não há como redefinir senha pelo site.
- Restos da primeira versão, que podem ser apagados pelos donos: o repositório `Bolivian0/mapa-vazamentos` e o projeto Firebase `mapa-vazamentos-src2`, numa conta pessoal.
