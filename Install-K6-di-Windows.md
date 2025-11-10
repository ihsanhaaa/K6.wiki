
<img width="667" height="503" alt="image" src="https://github.com/user-attachments/assets/9a4ce133-0838-4255-b439-b96d66a9890e" />

Remove-Item -Recurse -Force C:\ProgramData\chocolatey -ErrorAction SilentlyContinue

Remove-Item "$env:ChocolateyInstall" -Recurse -Force -ErrorAction SilentlyContinue

Test-Path C:\ProgramData\chocolatey

Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

choco -v

choco install k6 -y

k6 v0.51.0

<img width="629" height="209" alt="image" src="https://github.com/user-attachments/assets/2742a60a-0ccb-40f6-900a-36b4f94dce01" />
