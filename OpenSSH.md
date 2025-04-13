<如何確認「本機」有安裝 OpenSSH>
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Client*'

已安裝
Name  : OpenSSH.Client~~~~0.0.1.0
State : Installed

如果沒安裝，執行以下指令安裝
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0

<如何判斷「遠端主機」允許 SSH 登入>
ssh your_user@your.server.com