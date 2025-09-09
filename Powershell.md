## Call api with PowerShell

Invoke-RestMethod -Uri YourUrl -Method Method -Headers @{ HeaderName = HeaderValue }

### Examples
=> invoke-webrequest -uri https://localhost:7266/api/weatherforcast/getData?id=110

=> Invoke-WebRequest -Uri https://localhost:7266/api/weatherforcast -Method Post -Body '{"id": 4, "name": "Ana"}' -ContentType "application/json"

=> invoke-webrequest -uri https://localhost:7266/api/weatherforcast/getData?id=110 -Headers $headers
OR invoke-webrequest -uri https://localhost:7266/api/weatherforcast/getData?id=110 -Headers @{ "lang" = 999 }

=>
### 1. Define the URL with the query string parameter (?id=123)
$url = "http://localhost:5203/WeatherForecast/getData?id=123"

### 2. Define the headers. The 'lang' value goes here.
$headers = @{
    "lang" = 999  
}

### 3. Send the GET request
$response = Invoke-RestMethod -Uri $url -Method Get -Headers $headers

### 4. Display the response
$response

# Api

app.MapGet("/api/user/get", (int id) =>
{
    if (id == 1)
        return new List<string> { "addr1", "addr2" };
    else return new List<string>();
});

app.MapPost("api/user/add", (ResponseDto dto) =>
{
    return dto.Id+" added";
});

app.MapPut("api/user/modify/{id}", (int id ,ResponseDto dto) =>
{
    return id+" modified with name "+dto.Name;
});

app.MapDelete("api/user/delete/{id}", (int id ) =>
{
    return id + " deleted";
});


invoke-webrequest -uri https://localhost:7266/api/user/get?id=1

invoke-webrequest -uri https://localhost:7266/api/user/modify/1 -method Put -Body '{"id":2,"name":"sam"}' -ContentType "application/json"

invoke-webrequest -uri https://localhost:7266/api/user/add -method Post -Body '{"id":3,"name":"bob"}' -ContentType "application/json"

invoke-webrequest -uri https://localhost:7266/api/user/delete/1 -method Delete