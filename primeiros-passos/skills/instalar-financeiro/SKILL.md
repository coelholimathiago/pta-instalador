---
name: instalar-financeiro
description: Guia quem é da PTA, pelo navegador, a liberar e instalar o plugin privado Financeiro PTA (agente CFO). Use SEMPRE que a pessoa disser "instalar o financeiro", "liberar o plugin", "primeiros passos", "começar", "como uso o CFO", "não aparece o Financeiro PTA", "o marketplace pediu token", "pediu token de acesso pessoal", ou logo depois de instalar este plugin. A pessoa não é técnica - nada de terminal; tudo por cliques, com o Claude abrindo as páginas.
---

# Liberar o plugin Financeiro PTA

A pessoa **não é técnica**. Regras de conversa:
- Um passo por vez. Frases curtas. Diga exatamente onde clicar e espere ela
  dizer que fez antes de seguir.
- Nunca peça para abrir terminal, PowerShell ou instalar programa.
- Nunca peça para ela colar senha ou token no chat. O token vai direto no
  campo do app (passo 4). Se ela colar no chat, diga para apagar a mensagem
  e gerar outro (passo 3).

## Como abrir as páginas

Se você tem as ferramentas do **Claude in Chrome** (`mcp__claude-in-chrome__*`)
ou do navegador do app (`Claude_Browser`), abra cada página para a pessoa e
mostre onde clicar (tire um print, aponte o botão). Clique você mesmo só em
navegação; **os botões que criam ou aceitam algo (Accept invitation, Generate
token) quem clica é a pessoa**. Se não tem navegador, mande o link e descreva
o botão.

Repositório do plugin: `coelholimathiago/pta-plugins` (privado).

## Passo 1 · Conta no GitHub

Pergunte se ela já tem conta no GitHub e qual é o usuário.
- Não tem: abra https://github.com/signup e acompanhe até ela entrar.
- Tem: abra https://github.com e confira se está logada (foto no canto).

Diga a ela para mandar o **usuário do GitHub** ao Thiago, que faz o convite.

## Passo 2 · Aceitar o convite

Abra https://github.com/coelholimathiago/pta-plugins/invitations
- Aparece "Accept invitation": peça para ela clicar.
- Página 404 ou sem convite: o convite ainda não saiu, ou foi para outra
  conta. Peça para confirmar o usuário com o Thiago e tentar depois.
Pronto quando https://github.com/coelholimathiago/pta-plugins abrir para ela.

## Passo 3 · Gerar a chave de acesso (token)

Abra este link (já vem preenchido):
https://github.com/settings/tokens/new?scopes=repo&description=Claude%20-%20plugin%20PTA

Na página, guie:
1. **Expiration**: escolher **No expiration** (assim ela nunca mais faz isso).
   Se a empresa não deixar, escolha o maior prazo e avise que vai repetir no vencimento.
2. Deixe marcado só o quadrado **repo** (já vem marcado).
3. Rolar até o fim e clicar **Generate token**.
4. Clicar no ícone de **copiar** ao lado do código que começa com `ghp_`.
   Esse código só aparece uma vez: se ela fechar a página antes de colar,
   gera outro pelo mesmo link.

Não use o token "fine-grained": ele não enxerga repositório de conta pessoal
de outra pessoa.

## Passo 4 · Colar no Claude

No app do Claude (ou em claude.ai):
**Personalizar › Plugins › Adicionar › Adicionar marketplace**
- URL: `coelholimathiago/pta-plugins`
- Token de acesso pessoal: **Ctrl+V**
- **Sincronizar**

Depois, na lista, abrir **Financeiro PTA**, clicar **Adicionar** e ligar
**Sincronizar automaticamente** no marketplace (assim as atualizações chegam sozinhas).

## Passo 5 · Primeiro uso

Peça para ela abrir uma conversa nova e perguntar *"como está a Bússola do mês?"*.
Na primeira vez abre a página de login da **Central**: mesmo e-mail e senha
de sempre. Se aparecer "sem acesso aos dados financeiros", o cadastro dela
na Central precisa ser gestor ou ter a área financeiro: falar com o Thiago.

## Problemas comuns

| O que aparece | O que fazer |
|---|---|
| "Este marketplace não pôde ser acessado" | Token errado ou sem o quadrado **repo**, ou convite não aceito. Refaça os passos 2 e 3 |
| Token venceu (meses depois o plugin parou de atualizar) | Passo 3 de novo e cole no marketplace (Personalizar › Plugins › marketplace › editar) |
| Não acha "Personalizar" | No app: menu do seu nome/canto inferior › Personalizar. No site: claude.ai/customize/plugins |
