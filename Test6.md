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



public RegistrationApiTest() {
    _config = new ConfigurationBuilder()
        .SetBasePath(AppContext.BaseDirectory)
        .AddJsonFile("appsettings.json")
        .Build();

    _apiUrl = _config["Api:EnrollmentUrl"]!;

    nLogSettings = _config.GetSection("NLog").Get<NLogSettings>() ?? new NLogSettings();
           
    LogHelper.configure(nLogSettings);
    _testTokenList = getTestTokenList();

    var handler = new HttpClientHandler { UseDefaultCredentials = true };
    _httpClient = new HttpClient(handler);
}