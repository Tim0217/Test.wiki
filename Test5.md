我使用以下指令, 執行msbuild,並發行程式
"C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\msbuild.exe"   "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln" /p:DeployOnBuild=true /p:Configuration=Release /p:TransformConfigFiles=true /p:Clean=true /p:DeleteExistingFiles=true /p:OutDir=D:\TempDeployee /p:CreatePackageOnPublish=false /p:PackageAsSingleFile=false  /p:UseWPP_CopyWebApplication=true /p:PipelineDependsOnBuild=false

但會出現以下問題

Package:
  正在使用下列設定叫用 Web Deploy 產生封裝:
  $(LocalIisVersion) 是 10
  $(DestinationIisVersion) 是 10
  $(UseIis) 是 True
  $(IisUrl) 是 https://localhost:44394/
  $(IncludeIisSettings) 是 False
  $(_DeploymentUseIis) 是 False
  $(DestinationUseIis) 是 False
  正在建立目錄 "D:\TempDeployee\_PublishedWebsites\ERIS_Package"。
GetMSDeployInstalledVersionPath:
  $(_DefaultMSDeployMaxVersion) 是 0
GenerateMsdeployManifestFiles:
  產生 Web Deploy 封裝/發佈的來源資訊清單檔案 ...
C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Microsoft\VisualStudio\v17.0\Web\Microsoft.Web.P
ublishing.targets(3921,5): error : 封裝/發佈工作 Microsoft.Web.Publishing.Tasks.IsCleanMSDeployPackageNeeded 無法載入 Web Deploy
組件。Microsoft Web Deploy 並未正確安裝在這部電腦上。建議使用 Microsoft Web Deploy v3 或更新版本。 [D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS\E
RIS.csproj]
專案 "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS\ERIS.csproj" (預設目標) 建置完成 -- 失敗。

專案 "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln" (預設目標) 建置完成 -- 失敗。


建置失敗。

"D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln" (預設目標) (1) ->
"D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS\ERIS.csproj" (預設目標) (2) ->
(CheckAndCleanMSDeployPackageIfNeeded 目標) ->
  C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Microsoft\VisualStudio\v17.0\Web\Microsoft.Web
.Publishing.targets(3921,5): error : 封裝/發佈工作 Microsoft.Web.Publishing.Tasks.IsCleanMSDeployPackageNeeded 無法載入 Web Deplo
y 組件。Microsoft Web Deploy 並未正確安裝在這部電腦上。建議使用 Microsoft Web Deploy v3 或更新版本。 [D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS
\ERIS.csproj]

    0 個警告
    1 個錯誤

經過時間 00:00:13.87