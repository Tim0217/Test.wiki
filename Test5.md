我將appsettings.Development.json 與 appsettings.Production.json都故意寫成 測試環境的連接字串, 目的是確保系統一定要抓到測試的連接字串, 但居然還是抓到正式, 我發現系統根本不會用appsettings.Development.json 或appsettings.Production.json去置換appsettings.json, 而是直接取appsettings.json, 因appsettings.json還是正式的, 我手動修改appsettings.json就可以, 但這樣不合理, 應該要用appsettings.Development.json 或appsettings.Production.json
去置換才對, 是我認知錯了嗎, 底下是我的web.config設定, 明明也是設成Development, 但就是沒有用appsettings.Development.json去置換
<environmentVariables>
          <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Development" />
        </environmentVariables>