Welcome to the BungieSharper wiki!

## Getting Started
BungieSharper supports .NET Standard 2.0/2.1, .NET Core 2.1/3.1, and .NET 5.0.  
BungieSharper is available on NuGet [here.](https://www.nuget.org/packages/BungieSharper)

### Steps:
- Add a reference to BungieSharper from your project, via NuGet, source, or build artifact.
- Create a new instance of `BungieSharper.Client.BungieApiClient`
- Pass an API key from [Bungie's application portal](https://www.bungie.net/en/Application/) to the constructor
- **[Strongly recommended but not required]** pass in a User-Agent string to the constructor
- Optional: change the rate limit on the client.
  - The current maximum Bungie allows is 25 requests/second to my knowledge.
    - BungieSharper thus has a hardcoded maximum of 25 req/sec.
  - The default maximum is 15 requests/second.
- Use `{BungieApiClient instance}.ApiEndpoints.{endpoint name}`
  - e.g. `bungieClient.ApiEndpoints.Destiny2_SearchDestinyPlayer`

From this point on, Bungie's documentation is pretty much all you'll need.