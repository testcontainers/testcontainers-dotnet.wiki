Testcontainers .NET uses the builder design pattern to configure, create and delete Docker resources. It prepares and initializes your test environment and disposes everything after your tests finished — whether the tests are successful or not.

Use your configuration or test environment over and over again, regardless if the tests run on a development machine, a CI environment or in [Testcontainers Cloud][95ec0ac3].

## xUnit.net

Testcontainers .NET integrates well into xUnit.net. Both rely on async APIs, and xUnit.net’s [shared context][93459131] offers several methods to access resources efficient among different tests and scopes. The example below builds a Docker image and shares it with the dependent test:

```csharp
public sealed class WeatherForecast : IAsyncLifetime
{
  public IDockerImage Image { get; }
    = new DockerImage("weather-forecast:0.1.0");

  public Task InitializeAsync()
  {
    return new ImageFromDockerfileBuilder()
      .WithName(this.Image)
      .WithDockerfile("Dockerfile")
      .WithDockerfileDirectory(CommonDirectoryPath.GetGitDirectory(), "src")
      .Build();
  }

  public Task DisposeAsync()
  {
    return Task.CompletedTask;
  }
}
```

Just before the first test run, xUnit.net creates an instance of `WeatherForecast` and passes it to the test class. Each test creates a new instance of `WeatherForecastTest` and spins up a container. To share the same container among different tests, use the approach from above and pass the shared container instance to the test class constructor. This works not only for images or containers, but also for any other Docker resource like networks or volumes.

```csharp
public sealed class WeatherForecastTest : IClassFixture<WeatherForecast>, IAsyncLifetime
{
  private const ushort HttpPort = 5000;

  private const ushort HttpsPort = 5001;

  private readonly ITestcontainersContainer container;

  public WeatherForecastTest(WeatherForecast weatherForecast)
  {
    this.container = new TestcontainersBuilder<TestcontainersContainer>()
      .WithImage(weatherForecast.Image)
      .WithPortBinding(HttpPort, true)
      .WithPortBinding(HttpsPort, true)
      .WithWaitStrategy(Wait.ForUnixContainer()
        .UntilPortIsAvailable(HttpPort)
        .UntilPortIsAvailable(HttpsPort))
      .Build();
  }

  [Fact]
  public async Task GetWeatherForecast()
  {
    var requestUriBuilder = new UriBuilder("http", this.container.Hostname, this.container.GetMappedPublicPort(HttpPort), "weatherforecast");

    using (var httpClient = new HttpClient())
    {
      var response = await httpClient.GetAsync(requestUriBuilder.Uri)
        .ConfigureAwait(false);
      Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    }
  }

  public Task InitializeAsync()
  {
    return this.container.StartAsync();
  }

  public Task DisposeAsync()
  {
    return this.container.DisposeAsync().AsTask();
  }
}
```

It is not necessary to do the clean up, although it is a good practice. Testcontainers .NET tracks the Docker resources that belong to the test session and cleans up any leftovers.

[95ec0ac3]: https://www.testcontainers.cloud
[93459131]: https://xunit.net/docs/shared-context
