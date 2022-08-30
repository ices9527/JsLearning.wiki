1. Create "Standalone TypeScript Angular Project" in VS2022
2. In the same solution, add ASP.NET Core Web API project, named "GlobalMarket API"
3. Right click GlobalMarketAPI project and choose Properties. Go to the _Debug _menu and select Open _debug launch profiles_ UI option
4. Uncheck the _Launch Browser_ option
5. Set the Startup Project -
> right-click the solution and select _Set Startup Project_. Change the startup project from _Single startup project_ to _Multiple startup projects_. Select _Start _for each project’s action.
> Next, select the backend project and move it above the frontend, so that it starts up first.
6. Change Angular Proxy Setting - 
> Check APP URL in GlobalMarketAPI launch profiles UI.
> go to the proxy.conf.js
7. press “F5” or click “Start”

## Error
Your connection is not private. Attackers might be trying to steal your information from localhost

The error is caused because the certificates used during running/debugging provided by the .NET 5 SDK have not been trusted on the localhost. The DotNet CLI provides a command-line for trusting these certificates:
dotnet dev-certs https --trust