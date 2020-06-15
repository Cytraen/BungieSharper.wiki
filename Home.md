Welcome to the BungieSharper wiki!

## Getting Started
BungieSharper only supports .NET Core 3.0+ or .NET Standard 2.1+, as anything earlier does not support `System.Text.Json.`  
You will have to compile from source, as in my opinion this is nowhere near ready enough for a v0.1 release, let alone for NuGet.  

### Steps:
- Add a reference to BungieSharper from your project
- Create a new instance of `BungieSharper.Client.BungieApiClient`
- Pass an API key from [Bungie's application portal](https://www.bungie.net/en/Application/) to the constructor
- **[Strongly recommended but not required]** pass in a User-Agent string to the constructor
- Optional: change the rate limit on the client. The current maximum Bungie allows is 25/second to my knowledge.
- Use `BungieApiClient.ClientEndpoints.{endpoint name}`

From this point on, Bungie's documentation is pretty much all you'll need.