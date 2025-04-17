太好了，這是專為你的 ERIS 專案 設計的完整 Groovy hook 腳本，包含：

只針對 ADM/ERIS.git 專案

只針對 master 分支

呼叫 PowerShell 執行建置腳本

產出 Log 方便你追蹤



---

✅ 檔名與位置

請將下列內容儲存為：

D:\gitblit\data\groovy\post-receive.d\10_buildERIS.groovy


---

✅ 腳本內容（Groovy）

import java.lang.Runtime

// 確認是 ERIS 專案
if (repository.name == "ADM/ERIS.git") {

    // 檢查是否 push 到 master 分支
    def isMaster = refChanges.any { ref -> ref.ref == "refs/heads/master" }

    if (isMaster) {
        def logFile = new File("D:/build/ERIS_hook_log.txt")
        logFile << "\n[Hook Triggered] ${new Date()} - Push to master detected.\n"

        def command = [
            "powershell.exe",
            "-ExecutionPolicy", "Bypass",
            "-File", "D:/gitblit/data/git/ADM/ERIS.git/hooks/test.ps1"
        ]

        try {
            def proc = new ProcessBuilder(command)
                    .redirectErrorStream(true)
                    .start()

            def output = proc.inputStream.text
            def exitCode = proc.waitFor()

            logFile << "[Exit Code] ${exitCode}\n"
            logFile << "[Output]\n${output}\n"

        } catch (Exception e) {
            logFile << "[Error] ${e.message}\n"
        }
    }
}


---

✅ PowerShell test.ps1 建議加上開頭 log

例如：

"=== ERIS 自動建置開始 $(Get-Date) ===" | Out-File "D:\build\ERIS_hook_log.txt" -Append


---

✅ 接下來可以做的事

若你之後想自動執行：

msbuild 或 dotnet build

壓縮/搬移檔案到特定目錄

自動部署到 IIS


我都可以幫你寫在 test.ps1 裡。

你要不要我幫你整理一個 test.ps1 的範例，自動建置後輸出到 D:\build\ERIS？

