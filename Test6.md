 var nLogSettings = hostContext.Configuration.GetSection("NLog").Get<NLogSettings>() ?? new NLogSettings();


public class NLogSettings
{

    public string debugFileName { get; set; } = string.Empty;
    public string infoFileName { get; set; } = string.Empty;
    public string errorFileName { get; set; } = string.Empty;
    public string databaseTargetConnectionString { get; set; } = string.Empty;

    public string tableName { get; set; } = string.Empty;
}

  var nLogSettings = hostContext.Configuration.GetSection("NLog").Get<NLogSettings>() ?? new NLogSettings();
  LogHelper.configure(nLogSettings);