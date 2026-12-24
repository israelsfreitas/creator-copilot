# Instalar a Creator Copilot para alguém (guia para Claude Code, Codex e outros)

A pessoa pediu a instalação e provavelmente não programa. Fale em português simples e diga antes, em uma frase, o que vai fazer. Não precisa de administrador.

## 1. Confira o sistema

- Mac: `uname -m` precisa dar `arm64`. Em Mac Intel, pare e avise que não funciona.
- Windows 10 ou 11, 64 bits.
- O Google Chrome precisa estar instalado.

## 2. Rode o instalador (uma vez)

Se quiser, baixe e leia o arquivo antes de rodar.

Mac:

```bash
curl -fsSL https://github.com/israelsfreitas/creator-copilot/releases/latest/download/instalar-mac.sh | bash
```

Windows, no PowerShell:

```powershell
irm https://github.com/israelsfreitas/creator-copilot/releases/latest/download/instalar-windows.ps1 | iex
```

Ele confere o SHA-256 do pacote, instala o app e a extensão, liga o app e libera as IAs que já têm login. Se o computador não tiver nenhuma IA, pergunte qual conta a pessoa tem e rode de novo:

- Mac: a mesma linha, terminando em `| bash -s -- --ia claude` ou `| bash -s -- --ia codex`
- Windows: antes da linha, rode `$env:CC_IA = "claude"` ou `$env:CC_IA = "codex"`

## 3. Peça a parte do Chrome

O Chrome não deixa nenhum programa fazer isto. Peça à pessoa, um passo por vez, e espere ela confirmar:

1. Abrir `chrome://extensions` e ligar o **Modo do desenvolvedor** (canto de cima, à direita).
2. Clicar em **Carregar sem compactação**.
3. Escolher a pasta **extensao**, em **Creator Copilot**, na pasta pessoal (Mac: `~/Creator Copilot/extensao`; Windows: `%USERPROFILE%\Creator Copilot\extensao`). Abra essa pasta para ela.

## 4. Confira

```bash
curl -s http://127.0.0.1:8787/health
curl -s -H "X-Creator-Copilot: 1" "http://127.0.0.1:8787/api/brains?rescan=1"
curl -s -H "X-Creator-Copilot: 1" "http://127.0.0.1:8787/api/update/status?force=1"
```

No Windows, use `curl.exe`.

- `health` deve trazer `"ok": true`.
- `brains` deve ter ao menos uma IA com `"installed": true`, `"logged_in": true` e liberada em `"allowed"`. Se só faltar o login: `claude auth login` ou `codex login`; a pessoa entra na conta no navegador. Nunca peça nem digite a senha dela.
- `update/status` deve trazer `"managed": true`.

Peça à pessoa para abrir um canal no YouTube e clicar na aba **Creator Copilot**.

## Regras

- Não mude os arquivos da extensão: ela se desliga se algum for alterado.
- Não mova nem apague a pasta `Creator Copilot`.
- Atualização: botão **Atualizar** no ícone da extensão. Rodar o instalador de novo também atualiza, sem apagar os dados.
- Se algo falhar, mostre a mensagem de erro à pessoa e sugira mandá-la a quem enviou o link. Registro do app: Mac `~/Library/Application Support/CommentCopilot/bridge.log`; Windows `%APPDATA%\CreatorCopilot\bridge.log`.
