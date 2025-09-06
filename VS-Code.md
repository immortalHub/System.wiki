ٍExtensions:
C#

.NET Install Tool

### Creation:
Press Ctrl + ` (backtick) to open the terminal

dotnet new console -n HelloWorld

dotnet new webapi -n HelloWorld

cd HelloWorld

dotnet new webapi -n MyFirstAuthApp --no-restore --force
cd MyFirstAuthApp

### Add package
dotnet add package MediatR

dotnet add package MediatR.Extensions.Microsoft.DependencyInjection


dotnet add package Microsoft.AspNetCore.OpenApi --source https://api.nuget.org/v3/index.json

dotnet --version

dotnet --list-sdks

dotnet --info

### open project
after cd => code .

### run
dotnet build

dotnet run

dotnet clean

(To stop the server, press Ctrl+C in the terminal.)

### if error in creation of project
dotnet new webapi -n MyFirstAuthApp --no-restore --force

cd MyFirstAuthApp

dotnet add package Microsoft.AspNetCore.OpenApi --source https://api.nuget.org/v3/index.json

dotnet restore --source https://api.nuget.org/v3/index.json

cd MyFirstAuthApp

code .

dotnet run
