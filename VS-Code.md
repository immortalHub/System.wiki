## ٍInstall Extensions:
C#

.NET Install Tool

C# Dev Kit


## Integrated Terminal Commands

.NET: New Project =>

 dotnet new webapi -n HelloWorld

dotnet new console -n HelloWorld

dotnet new web -n SimpleMiddleware

.NET: Restore Packages =>  dotnet restore

.NET: Build Project=> dotnet build

.NET: Run Project => dotnet run

NET: Run Tests => dotnet test

.NET: Add Package => dotnet add package Newtonsoft.Json

.NET: Add Reference => dotnet add reference ../MyLibrary/MyLibrary.csproj

cd

code .

## Version Control (Git)
Open Source Control View => Ctrl+Shift+G

Commit All => Ctrl+Enter (in Git panel)

Stage Change=> + (next to file in Git panel)

clone=> Ctrl+Shift+P -> Git: Clone

push => Ctrl+Shift+P -> Git: Push

pull => Ctrl+Shift+P -> Git: Pull

Show Git Output=> Ctrl+Shift+P -> Git: Show Git Output

publish local repository commits to a new repository =>
Copy the Remote URL
Ctrl+Shift+P=> Git: Add Remote => (Enter) => 

## Git commands
git init

git add .

git commit -m "Initial commit"

 Add the remote repository (named 'origin')
git remote add origin https://github.com/your-username/your-repo-name.git

git push -u origin main
git push --force

remove branch: git branch -d branchName  &   git push origin -d branchName

### Creation:
Ctrl + Shift + P => 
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
  

Ctrl+K+D => Shift+Alt+F