我有一個專案使用Git做版控，並且從config觀察Git位置為url = ssh://xxxUser@xxxxhost/ADM/ERIS.git
而我實際遠端連到Git Server,也有觀察到此專案的Git物件，位置是:D:\gitblit\data\git\ADM

我按你說的在hooks目錄, 建一個檔案為post-receive (沒有副檔名), 而檔案內容如下
#!/bin/sh
powershell -ExecutionPolicy Bypass -File "D:/gitblit/data/git/ADM/ERIS.git/hooks/test.ps1"

而同時在此hooks目錄我也準備了test.ps1,內容如下
# test.ps1

Write-Host "=== [eHealth] 自動化建置開始 ==="

# 設定來源（eHealth repo 工作目錄 clone 的地方）
$repoPath = "D:\GitRepos\ERIS"
$buildOutput = "D:\build\ERIS"

# 如果尚未有 working repo，clone 一份
if (-not (Test-Path $repoPath)) {
    git clone "D:\gitblit\data\git\ADM\ERIS.git" $repoPath
} else {
    cd $repoPath
    git pull origin master
}

# 建置之前清除輸出資料夾
if (Test-Path $buildOutput) {
    Remove-Item -Recurse -Force $buildOutput
}

但當我測試,我任意修改一個檔案commit後,再執行push,但感覺這腳本沒運作, 因為$repoPath = "D:\GitRepos\ERIS" 沒有clone出來的程式
