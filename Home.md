Welcome to the BungieSharper wiki!

## Getting Started
BungieSharper supports .NET 5.0.  
Older versions additionally support .NET Standard 2.0/2.1 and .NET Core 2.1/3.1
- This guide is only for the newest versions, you'll want to look in the page history for guides on older versions.

BungieSharper is available on [NuGet,](https://www.nuget.org/packages/BungieSharper) [GitHub Packages,](https://github.com/ashakoor/BungieSharper/packages/) [the releases page](https://github.com/ashakoor/BungieSharper/releases) or as artifacts from [GH Actions.](https://github.com/ashakoor/BungieSharper/actions/workflows/main.yml)

### Usage:
- Add a reference to BungieSharper from your project.
- Create a new instance of [`BungieSharper.Client.BungieClientConfig`](https://github.com/ashakoor/BungieSharper/blob/main/BungieSharper/Client/BungieClientConfig.cs) and populate properties as needed via [object initialization.](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/how-to-initialize-objects-by-using-an-object-initializer)
  - You **must** pass an API key. You can get one [here.](https://www.bungie.net/en/Application/)
- Create a new instance of `BungieSharper.Client.BungieApiClient`, passing the `BungieClientConfig` in the constructor
- Use `{BungieApiClient instance}.Api.{endpoint name}`
  - e.g. `bungieClient.Api.Destiny2_SearchDestinyPlayer`

From this point on, [Bungie's documentation](https://bungie-net.github.io/multi/index.html) is pretty much all you'll need.  
For completeness, BungieSharper also includes Bungie's documentation in the docstrings.