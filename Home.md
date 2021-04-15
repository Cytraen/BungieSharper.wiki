Welcome to the BungieSharper wiki!

## Getting Started
BungieSharper supports .NET 5.0, .NET Standard 2.1, and .NET Core 3.1.  
Versions before `0.7.0` additionally support .NET Standard 2.0 and .NET Core 2.1.

It's available on [NuGet,](https://www.nuget.org/packages/BungieSharper) [GitHub Packages,](https://github.com/ashakoor/BungieSharper/packages/) [the releases page](https://github.com/ashakoor/BungieSharper/releases) or as artifacts from [GH Actions.](https://github.com/ashakoor/BungieSharper/actions/workflows/main.yml)

### Usage:
- Add a reference to BungieSharper from your project, via NuGet, source, or build artifact.
- Create a new instance of `BungieSharper.Client.BungieApiClient`
- Pass an API key from [Bungie's application portal](https://www.bungie.net/en/Application/) to the client
  - This can be done via constructor or `{client instance}.SetApiKey`
- **[Strongly recommended but not required]** pass in a User-Agent string to the constructor or `{client instance}.SetUserAgent`
  - For example, `Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/47.0`
  - BungieSharper will include itself at the end of any User-Agent you set, like how most modern browsers include extensions
  - The UA set in the tests is: `BungieSharper.Tests/0.7.2 (+github.com/ashakoor/BungieSharper)`
- Optional: change the rate limit on the client.
  - The current maximum Bungie allows is 25 requests/second to my knowledge.
  - BungieSharper has a hardcoded maximum of 50 req/sec, and will throw an exception if you try to go over that.
  - The old (before `v0.7.2-beta.1`) limits used to be 15 req/sec default and 25 req/sec maximum
  - The default maximum is 10 requests/second.
- Use `{BungieApiClient instance}.Api.{endpoint name}`
  - e.g. `bungieClient.Api.Destiny2_SearchDestinyPlayer`

From this point on, [Bungie's documentation](https://bungie-net.github.io/multi/index.html) is pretty much all you'll need.  
For completeness, BungieSharper also includes Bungie's documentation in the docstrings.