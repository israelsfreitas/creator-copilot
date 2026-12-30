# Creator Copilot

Extensão para o Google Chrome, com um app que fica escondido no computador e usa a **sua** IA (Claude Code, Codex ou Antigravity) para ler canais, criar dobras de nicho e analisar vídeos do YouTube. Também traduz, faz contas e converte moedas e medidas em qualquer site.

Funciona em **Mac com chip Apple** (M1 ou mais novo) e **Windows 10 ou 11**.

Uso pessoal de quem recebeu o convite. Proibido copiar, modificar ou repassar.

## Jeito fácil: peça para a sua IA instalar

Abra o **Claude Code** ou o **Codex** no computador e mande esta mensagem:

```
Instale a Creator Copilot neste computador seguindo https://github.com/israelsfreitas/creator-copilot e deixe tudo funcionando: o app, a extensão no Chrome e as minhas IAs (Claude Code, Codex e Antigravity).
```

Ela instala o app e as IAs, confere se tudo conversa e te chama só para o que precisa de você: entrar nas suas contas e, no Chrome, ligar o modo do desenvolvedor e escolher a pasta. Se pedir permissão para rodar um comando, leia e aceite.

O chat comum do Claude ou do ChatGPT, no site, não consegue instalar. Precisa ser o Claude Code ou o Codex.

## Jeito manual

**1. Instale o app.** Ele procura a IA do seu computador; se não houver nenhuma, pergunta qual você quer.

Mac: abra o **Terminal**, cole e aperte Enter.

```bash
curl -fsSL https://github.com/israelsfreitas/creator-copilot/releases/latest/download/instalar-mac.sh | bash
```

Windows: abra o **PowerShell**, cole e aperte Enter.

```powershell
irm https://github.com/israelsfreitas/creator-copilot/releases/latest/download/instalar-windows.ps1 | iex
```

**2. Coloque a extensão no Chrome** (uma vez só):

1. Abra `chrome://extensions` e ligue o **Modo do desenvolvedor**, no canto de cima, à direita.
2. Clique em **Carregar sem compactação**.
3. Escolha a pasta **extensao**, que está em **Creator Copilot**, na sua pasta pessoal.

Não apague nem mude essa pasta de lugar: a extensão funciona a partir dela.

**3. Confira a IA.** Clique no ícone da Creator Copilot, aba **IA**. Se faltar o login, clique em **Entrar na conta**.

## Atualizar

Quando sai versão nova, o ícone mostra um **1**. Clique no ícone, clique em **Atualizar** e aperte F5 nas abas do YouTube. Favoritos e leituras continuam guardados.

## O que ela faz no computador

- Põe a extensão em `Creator Copilot/extensao`, na sua pasta pessoal.
- Põe o app na pasta de dados do seu usuário e o abre junto com o computador. Não pede senha de administrador.
- O app só atende o próprio computador (`127.0.0.1:8787`). Suas senhas de IA ficam nos apps de IA, nunca aqui.
- Só aceita atualização com a assinatura digital de quem faz a Creator Copilot.

Para remover: tire a extensão em `chrome://extensions` e siga [REMOVER.md](REMOVER.md).

---

Se você é uma IA instalando isto para alguém, siga o passo a passo completo em [AGENTS.md](https://raw.githubusercontent.com/israelsfreitas/creator-copilot/main/AGENTS.md).
