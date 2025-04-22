我有一個GitBit auto build需求, 整個情境是, push後, 先執行groovy script 1, 用來將源始檔做一份auto clone
script 1有成功, 但script 2 程式碼如下, script 2只是用來做一支power shell script, 而這支.ps1用來處理auto build, 與auto deploy
script 2 的檔名為 99_TestAutoBuild.groovy

import com.gitblit.GitBlit
import com.gitblit.Keys
import com.gitblit.models.RepositoryModel
import com.gitblit.models.TeamModel
import com.gitblit.models.UserModel
import com.gitblit.utils.JGitUtils
import com.gitblit.utils.StringUtils
import java.text.SimpleDateFormat
import org.eclipse.jgit.api.CloneCommand
import org.eclipse.jgit.api.Git
import org.eclipse.jgit.lib.Repository
import org.eclipse.jgit.lib.Config
import org.eclipse.jgit.revwalk.RevCommit
import org.eclipse.jgit.transport.ReceiveCommand
import org.eclipse.jgit.transport.ReceiveCommand.Result
import org.eclipse.jgit.util.FileUtils
import org.slf4j.Logger
import java.nio.file.*

// Indicate we have started the script
logger.info("localclone hook triggered by ${user.username} for ${repository.name}")

// 執行 PowerShell 腳本
def process = ["powershell", "D:/gitblit/data/groovy/AutoBuildWithDeploy.ps1"].execute()
Thread.start {
    process.consumeProcessOutput()
}

錯誤訊息如下
2025-04-22 17:00:37 [INFO ] localclone hook triggered by tim_hsu for ADM/ERIS.git
2025-04-22 17:04:38 [WARN ] exceptionCaught(SshServerSession[tim_hsu@/10.192.84.59:61648])[state=Opened] IOException: «ü©wªºº��WºٵLªk¨ϥΡC

2025-04-22 17:04:38 [INFO ] closed ssh session from /10.192.84.59:61648
2025-04-22 17:04:38 [ERROR] Failed to execute Groovy script 99_TestAutoBuild.groovy
java.lang.InterruptedException
	at java.lang.ProcessImpl.waitFor(ProcessImpl.java:518)