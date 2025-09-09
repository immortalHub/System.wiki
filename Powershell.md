## Call api with PowerShell

invoke-webrequest -uri xxx (-Method Get)

=> invoke-webrequest -uri https://localhost:7266/api/weatherforcast/getData?id=110
------------------------------
Invoke-WebRequest -Uri xxx -Method Post `
-Body '{"message": "Hello from the client!"}' `
-ContentType "application/json"

=> Invoke-WebRequest -Uri https://localhost:7266/api/weatherforcast -Method Post -Body '{"id": 4, "name": "Ana"}' -ContentType "application/json"