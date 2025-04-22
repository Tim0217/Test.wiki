[console]::OutputEncoding = [System.Text.Encoding]::UTF8
try {
   & "D:\nuget\nuget.exe" restore "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln"
   & "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\msbuild.exe" "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln" /p:Configuration=Release
   & "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\msbuild.exe" "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln" /p:DeployOnBuild=true /p:Configuration=Release /p:TransformConfigFiles=true /p:Clean=true /p:DeleteExistingFiles=true /p:OutDir=D:\TempDeployee /p:CreatePackageOnPublish=false /p:PackageAsSingleFile=false  /p:UseWPP_CopyWebApplication=true /p:PipelineDependsOnBuild=false

} catch {
    Write-Host "Error ocourse：$($_.Exception.Message)"
  
}

Read-Host "press any key..."