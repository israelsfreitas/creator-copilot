# Instalar a Creator Copilot para alguém (guia para Claude Code, Codex e outros)

A pessoa pediu a instalação e provavelmente não programa. Fale em português simples e faça você tudo o que der. Peça a ela só o que está marcado com **[pessoa]**, um passo por vez, e espere a confirmação. Não precisa de administrador.

No fim, tudo isto precisa estar funcionando:

1. o app da Creator Copilot ligado no computador (é o conector entre a extensão e as IAs);
2. as IAs que a pessoa usa (Claude Code, Codex e Antigravity) instaladas, com login e liberadas;
3. a extensão no Chrome, conversando com o app.

Os comandos abaixo são do Mac. No Windows, use os da seção "Windows".

## 1. Confira o computador e pergunte as contas

```bash
uname -m; ls -d "/Applications/Google Chrome.app"
```

- `uname -m` precisa dar `arm64`. Em Mac Intel, pare e avise que não funciona.
- Sem o Chrome, peça para instalar de google.com/chrome antes.

**[pessoa]** Pergunte quais contas ela tem e quer usar. Uma já basta; as três dividem melhor o trabalho.

| Conta | IA | Programa |
|---|---|---|
| Claude (plano pago) | Claude Code | `claude` |
| ChatGPT | Codex | `codex` |
| Google | Antigravity | `agy` |

## 2. Instale as IAs escolhidas

O app usa a versão de linha de comando de cada IA. Ter só o aplicativo do Claude ou do Antigravity não basta: confira com os caminhos abaixo e instale o que faltar, pelo instalador oficial.

```bash
ls ~/.local/bin/{claude,codex,agy} /opt/homebrew/bin/{claude,codex,agy} /usr/local/bin/{claude,codex,agy} /Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex 2>/dev/null
```

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

## 3. Instale a Creator Copilot (uma vez)

Se quiser, baixe e leia o arquivo antes de rodar. Ele confere o SHA-256 do pacote, instala o app e prepara a pasta da extensão.

```bash
curl -fsSL https://github.com/israelsfreitas/creator-copilot/releases/latest/download/instalar-mac.sh | bash
```

Confira se o app ligou (deve trazer `"ok": true`):

```bash
curl -s http://127.0.0.1:8787/health
```

## 4. Faça o login de cada IA

Veja como cada uma está, do ponto de vista do app:

```bash
curl -s -H "X-Creator-Copilot: 1" "http://127.0.0.1:8787/api/brains?rescan=1"
```

Na resposta, olhe `installed` e `logged_in` de cada IA em `brains`, e se ela está em `allowed`. Não use `python3` para ler: em Mac novo, ele abre uma janela para instalar ferramentas da Apple.

Para cada IA escolhida com `logged_in` diferente de `true`, abra o login, uma por vez. O navegador abre. Rode em segundo plano, porque o comando espera a pessoa terminar:

- Claude Code: `~/.local/bin/claude auth login`
- Codex: `codex login`
- Antigravity: `agy login`

**[pessoa]** Entrar na própria conta no navegador. Nunca peça, leia nem digite a senha dela.

Se o comando não for encontrado, use o caminho completo achado no passo 2.

## 5. Libere as IAs no app

Deixe na lista só as que a pessoa escolheu e que já têm login:

```bash
curl -s -X POST -H "X-Creator-Copilot: 1" -H "Content-Type: application/json" -d '{"allowed":{"claude":true,"codex":true,"antigravity":true}}' http://127.0.0.1:8787/api/brains >/dev/null
```

Repita a consulta do passo 4: cada IA escolhida deve ter `installed`, `logged_in` e o valor em `allowed` como `true`.

## 6. Coloque a extensão no Chrome

O Chrome não deixa nenhum programa ligar o modo do desenvolvedor nem carregar a extensão: esses cliques são da pessoa. Prepare tudo antes, abrindo a página e copiando o caminho da pasta:

```bash
printf %s "$HOME/Creator Copilot/extensao" | pbcopy; open -a "Google Chrome" "chrome://extensions"
```

**[pessoa]** Peça, um por vez:

1. Ligar o **Modo do desenvolvedor**, no canto de cima, à direita. Se a página não abriu, digitar `chrome://extensions` na barra de endereço.
2. Clicar em **Carregar sem compactação**.
3. Na janela de escolher a pasta, apertar **Cmd + Shift + G**, colar com **Cmd + V**, apertar **Enter** e clicar em **Selecionar**.
4. Clicar no ícone de quebra-cabeça do Chrome e fixar a **Creator Copilot**.

## 7. Confira se tudo conversa

Espere 40 segundos depois do passo 6 e rode:

```bash
date +%T; grep "api/ext/pending" ~/Library/"Application Support"/CommentCopilot/bridge.log | tail -1; curl -s -H "X-Creator-Copilot: 1" "http://127.0.0.1:8787/api/update/status?force=1"
```

- A linha `api/ext/pending` com horário do último minuto prova que a extensão está ligada ao app. Sem ela, a extensão não foi carregada: volte ao passo 6.
- `"managed": true` prova que as atualizações vão chegar sozinhas.

**[pessoa]** Abrir um canal no YouTube (F5, se já estava aberto), clicar no ícone da Creator Copilot e ver, na aba **IA**, "App ligado" e "Conta conectada" nas IAs escolhidas.

Termine com um resumo curto: o que ficou pronto e o que falta, se faltar algo. Não faça leituras de teste com IA: cada uma gasta o limite do plano da pessoa.

## Windows (10 ou 11, 64 bits), no PowerShell

O fluxo é o mesmo. Troque os comandos:

- **Passo 2:**

```powershell
irm https://claude.ai/install.ps1 | iex
```

```powershell
irm https://chatgpt.com/codex/install.ps1 | iex
```

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

- **Passo 3** (sempre depois das IAs, para o app achar todas):

```powershell
irm https://github.com/israelsfreitas/creator-copilot/releases/latest/download/instalar-windows.ps1 | iex
```

- **Passos 4, 5 e 7:** use `curl.exe` no lugar de `curl`, ou `Invoke-RestMethod` com o cabeçalho `X-Creator-Copilot: 1`.
- **Se uma IA instalada aparecer como não instalada:** peça para reiniciar o computador e consulte de novo.
- **Passo 6:** a pasta é `%USERPROFILE%\Creator Copilot\extensao`. Copie com `Set-Clipboard "$env:USERPROFILE\Creator Copilot\extensao"`; a pessoa cola na barra de endereço da janela de escolher a pasta.
- **Registro do app:** `%APPDATA%\CreatorCopilot\bridge.log`.

## Regras

- Não mude os arquivos da extensão: ela se desliga se algum for alterado.
- Não mova nem apague a pasta `Creator Copilot`.
- Não desligue proteções do sistema nem do navegador para instalar.
- Atualização: botão **Atualizar** no ícone da extensão. Rodar o passo 3 de novo também atualiza, sem apagar os dados.
- Se algo falhar, mostre a mensagem de erro à pessoa e sugira mandá-la a quem enviou o link. Registro do app no Mac: `~/Library/Application Support/CommentCopilot/bridge.log`.
