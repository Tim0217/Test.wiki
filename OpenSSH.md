<如何確認「本機」有安裝 OpenSSH> <br>
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Client*' <br>

已安裝 <br>
Name  : OpenSSH.Client~~~~0.0.1.0 <br>
State : Installed <br>

如果沒安裝，執行以下指令安裝 <br>
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0 <br>

<如何判斷「遠端主機」允許 SSH 登入><br>
ssh your_user@your.server.com<br>