# Remover a Creator Copilot

Tire a extensão em `chrome://extensions` e rode a linha do seu sistema. Ela para o app e tira o início automático. Seus dados e a pasta da extensão continuam no computador; apague depois, se quiser.

Mac, no Terminal:

```bash
launchctl bootout gui/$(id -u)/com.creatorcopilot.bridge; rm ~/Library/LaunchAgents/com.creatorcopilot.bridge.plist
```

Windows, no PowerShell:

```powershell
Remove-ItemProperty HKCU:\Software\Microsoft\Windows\CurrentVersion\Run "Creator Copilot"; Get-Process pythonw -ErrorAction SilentlyContinue | Where-Object { $_.Path -like "$env:APPDATA\CreatorCopilot\*" } | Stop-Process
```

Dados: Mac `~/Library/Application Support/CommentCopilot`; Windows `%APPDATA%\CreatorCopilot`. Extensão: pasta `Creator Copilot`, na sua pasta pessoal.
