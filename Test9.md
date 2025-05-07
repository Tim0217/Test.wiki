# Debug 發佈
$configuration = "Debug"
$publishDir = "D:\TempDeployee_Debug"

# Release 發佈
# $configuration = "Release"
# $publishDir = "D:\TempDeployee_Release"

& "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\msbuild.exe" `
  "D:\GitAutocloneFiles\CloneWeb\ADM\ERIS\ERIS.sln" `
  /p:DeployOnBuild=true `
  /p:Configuration=$configuration `
  /p:WebPublishMethod=FileSystem `
  /p:PublishDir=$publishDir `
  /p:DeleteExistingFiles=true