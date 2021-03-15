BungieSharper has some features to make working with the Bungie API a little simpler. For example, it:

- Can download images/manifest files/etc. for you, via `{instance}.DownloadString` or `{instance}.DownloadFile`
  - This will only allow you to download content from Bungie.net, using *relative* URIs
- Will make the OAuth flow easier, using `{instance}.OAuth.*`
  - After passing a client ID to `{instance}.SetOAuthClientId` you can use `.OAuth.GetOAuthAuthorizationUrl` and send users to that URL to log into Bungie.net
  - After receiving the authorization code from the `code` query parameter, you can use `.OAuth.GetOAuthToken` to get the access token (and, for confidential clients, the refresh token)
  - You can pass the access token to every API method via the `authToken` optional parameter
  - For **"confidential"** clients: once the access token expires, you can use the refresh token with `.OAuth.RefreshOAuthToken` to get new access & refresh tokens.
- Provides a way, if you're insane enough, to deserialize the entire aggregate JSON manifest to a single C# object, via `.Entities.AggregateDestinyDefinitions`
  - As of the writing of this (2021-03-15) deserializing the latest aggregate manifest from an HDD takes ~8-10 seconds and consumes over 700MB of RAM.