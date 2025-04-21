public class RegistrationApiTest : IAsyncLifetime
{
    private readonly IConfiguration _config;
    private readonly List<TestToken> _testTokenList;
    private readonly string _apiUrl;
    private readonly int _campaignId;
    private readonly string _csvPath;
    private readonly HttpClient _httpClient;

    public RegistrationApiTest() {
        _config = new ConfigurationBuilder()
            .AddJsonFile("appsettings.json")
            .Build();

        _apiUrl = _config["Api:EnrollmentUrl"]!;
        _csvPath = _config["Output:CsvPath"]!;
        _testTokenList = getTestTokenList();

        var handler = new HttpClientHandler { UseDefaultCredentials = true };
        _httpClient = new HttpClient(handler);
    }

    private List<TestToken> getTestTokenList() {
       

        List<TestToken> resulltList = new List<TestToken>();

        TestToken token1 = new TestToken();
        token1.encryptedString = "2yKVJ83ZrkscuTWoPAIXWAmp0AZDFsICZ/aG04m+ZYBeZW+Hww/5vWa/QmpEtOv2YJ0AF0qB9O4nwFY8ofQdYDJQuuZJ7azR0TtWNr1LnJg=";
        resulltList.Add(token1);

        TestToken token2 = new TestToken();
        token2.encryptedString = "2yKVJ83ZrkscuTWoPAIXWAmp0AZDFsICZ/aG04m+ZYBeZW+Hww/5vWa/QmpEtOv28bYpydQsXN+up2ofCZmVNlFwvAMh8pxGdVyHHAC4RWc=";
        resulltList.Add(token2);

        return resulltList;
    }

    [Fact]
    public async Task ConcurrentEnrollmentTest() {
        var results = new ConcurrentBag<ProcessResult>();

        var tasks = _testTokenList.Select(async user =>
        {
            try {
                var postData = new {
                    encryptedString = user.encryptedString,
                   
                };

                //var response = await _httpClient.PostAsJsonAsync(_apiUrl, postData);
                //var content = await response.Content.ReadAsStringAsync();

                //results.Add((user.encryptedString, response.IsSuccessStatusCode, (int)response.StatusCode, content));

                var response = await _httpClient.PostAsJsonAsync(_apiUrl, postData);
                var processResult = await response.Content.ReadFromJsonAsync<ProcessResult>();
                results.Add(processResult); // 將結果添加到 results 集合中

            } catch (Exception ex) {
                results.Add(new ProcessResult { result = false, resultMessage = ex.Message }); // 將例外添加到 results 集合中
            }
        });

        await Task.WhenAll(tasks);
        WriteResultsToCsv(results);
    }

    private void WriteResultsToCsv(IEnumerable<ProcessResult> results) {
        var lines = new List<string> { "Result,Message" };
        lines.AddRange(results.Select(r => $"{r.result},{r.resultMessage.Replace("\"", "''")}\""));
        File.WriteAllLines(_csvPath, lines, Encoding.UTF8);
    }

    public Task InitializeAsync() => Task.CompletedTask;

    public Task DisposeAsync() {
        _httpClient.Dispose();
        return Task.CompletedTask;
    }
}