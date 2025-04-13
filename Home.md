 C:\Program Files\Microsoft Visual Studio\2022\Professional\MSBuild\Current\Bin> MSBuild.exe "D:\DevelopArea\ERIS\ERIS.sln" /p:Configuration=Release /t:Rebuild
MSBuild.exe : 無法辨識 'MSBuild.exe' 詞彙是否為 Cmdlet、函數、指令檔或可執行程式的名稱。請檢查名稱拼字是否正確，如果包
含路徑的話，請確認路徑是否正確，然後再試一次。
位於 線路:1 字元:1
+ MSBuild.exe "D:\DevelopArea\ERIS\ERIS.sln" /p:Configuration=Release / ...
+ ~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (MSBuild.exe:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException


Suggestion [3,General]: 找不到 MSBuild.exe 命令，但它確實存在於目前的位置。Windows PowerShell 預設並不會從目前的位置載入命令。如果您信任這個命令，請改為輸入 ".\MSBuild.exe"。如需詳細資料，請參閱 "get-help about_Command_Precedence" 。
PS C:\Program Files\Microsoft Visual Studio\2022\Professional\MSBuild\Current\Bin>