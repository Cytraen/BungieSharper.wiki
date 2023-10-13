Welcome to the BungieSharper wiki!

## Getting Started
BungieSharper targets .NET 6.0 and .NET 8.0, and is available on [NuGet](https://www.nuget.org/packages/BungieSharper), [GitHub Packages](https://github.com/Cytraen/BungieSharper/packages/), [the releases page](https://github.com/ashakoor/BungieSharper/releases), or as artifacts from [GH Actions.](https://github.com/Cytraen/BungieSharper/actions/workflows/main.yml)

### Usage:
- Add a reference to BungieSharper from your project.
- Create a new instance of [`BungieSharper.Client.BungieClientConfig`](https://github.com/ashakoor/BungieSharper/blob/main/BungieSharper/Client/BungieClientConfig.cs) and populate properties as needed via [object initialization.](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/how-to-initialize-objects-by-using-an-object-initializer)
  - You **must** pass an API key. You can get one [here.](https://www.bungie.net/en/Application/)
- Create a new instance of `BungieSharper.Client.BungieApiClient`, passing the `BungieClientConfig` in the constructor
- Use `{BungieApiClient instance}.Api.{endpoint name}`
  - e.g. `bungieClient.Api.Destiny2_SearchDestinyPlayer(...)`

From this point on, [Bungie's documentation](https://bungie-net.github.io/multi/index.html) is pretty much all you'll need.  
For completeness, BungieSharper also includes Bungie's documentation in the docstrings.

### Sample code
```csharp
using BungieSharper.Client;
using BungieSharper.Entities.Destiny;

var bungieClient = new BungieApiClient(new BungieClientConfig
{
    ApiKey = Environment.GetEnvironmentVariable("BUNGIE_API_KEY") ?? throw new NotImplementedException("You need an API key"),
    UserAgent = "BungieSharperSample/0.1.0",
    // Optional, only needed for OAuth
    // OAuthClientId = 0,
    // OAuthClientSecret = ""
});

var profile = await bungieClient.Api.Destiny2_GetProfile(
    4611686018467948914,
    BungieSharper.Entities.BungieMembershipType.TigerSteam,
    new List<DestinyComponentType>() { DestinyComponentType.Profiles }
    );
```