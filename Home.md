Welcome to the enbilulu wiki!

## Next Steps
This has now been through two iterations. it started as just libraries (ruby and php) for accessing a sqlite db. Then it became a DotNet NancyFx web api for accessing a sqlite db, along with a companion package wrapping RestSharp for accessing the API. That was a regression really. 

After all, sqlite calls itself a serverless db in the sense that it does not need a separate server and the client-server pattern to use. It can be used in the same process as the user program. Enbilulu had taken a step away from that for the purposes of a yak shave. So it then also became a dotnet library for accessing a sqlite database. The Web API then used that library.

On the other hand, I’ve had from the beginning an idea of trying to create this as a db itself. I don’t know what that looks like, but there it is.
