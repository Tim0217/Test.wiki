太棒了！你選擇 Gitblit 的 Groovy Hook 機制，這樣我們可以在 Gitblit push 完後，安全且穩定地觸發 PowerShell 自動建置。


---

✅ Gitblit Groovy Hook 機制簡介

Gitblit 支援在目錄：

D:\gitblit\data\groovy\post-receive.d\

放入 .groovy 腳本，當 Push 發生時就會依序執行這些 Hook。


---

✅ 目標：Push ERIS 專案後，呼叫 PowerShell 執行建置腳本

第一步：建立 Groovy Hook 腳本

建立檔案：

D:\gitblit\data\groovy\post-receive.d\buildERIS.groovy

內容如下（這是 Groovy 版的 hook）：

import java.lang.Runtime

// 只針對 ERIS 專案做事
if (repository.name == "ADM/ERIS.git") {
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

        println "[GroovyHook] 執行 PowerShell，ExitCode=${exitCode}"
        println output

    } catch (Exception e) {
        println "[GroovyHook] 執行 PowerShell 發生錯誤：${e.message}"
    }
}


---

第二步：確認 test.ps1 腳本存在於

D:\gitblit\data\git\ADM\ERIS.git\hooks\test.ps1

你可以在 test.ps1 裡加入測試用的寫檔：

"自動化腳本已被呼叫 $(Get-Date)" | Out-File "D:\hooklog.txt" -Append


---

第三步：重新 Push 測試

1. 在你的本機修改任一檔案並 commit


2. git push


3. 到 Gitblit Server 上查看 D:\hooklog.txt 有無新紀錄




---

✅ 可選擴充（我可以幫你加）


---

你現在可以先試試這個 Groovy hook 是否有被觸發

如果有成功，我可以幫你優化腳本、增加 log、發佈、壓縮、部署等自動化步驟。

要不要我幫你把整個 test.ps1 擴充為完整的自動建置腳本