我的power shell用來執行msbuild, 內容如下

[console]::OutputEncoding = [System.Text.Encoding]::UTF8
try {
   &  nuget restore "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln"
   & "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\msbuild.exe"   "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln" /p:Configuration=Release
 
} catch {
    Write-Host "Error ocourse：$($_.Exception.Message)"
  
}

Read-Host "Press Enter to continue..."

但會出現警告
MSBuild 自動偵測: 正在使用來自 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\bin' 的 msbuild 版本 '17.13.19.12613'。
C:\Users\tim.hsu.ma\AppData\Local\Temp\7\NuGetScratch\bl3q1eps.ypr.nugetrestore.targets(523,5): error MSB4062: 無法從組件 C:\Windows\system32\nuget.exe 載入 "NuGet.Build.Tasks.WarnForInvalidProjectsTask" 工作。無法載入檔案或組件 'file:///C:\Windows\system32\nuget.exe' 或其相依性的其中之一。 系統找不到指定的檔案。 請確認 <UsingTask> 宣告正確、該組件和其所有相依性都可使用，以及該工作包含一個實作 Microsoft.Build.Framework.ITask 的公用類別。 [C:\Users\tim.hsu.ma\AppData\Local\Temp\7\NuGetScratch\2kflhik4.zwu.nugetinputs.targets]