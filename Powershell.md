## Call api with PowerShell

$parsedResponse = Invoke-RestMethod -Uri <YourUrl> -Method <Method> -Headers @{ <HeaderName> = <HeaderValue> }

Invoke-WebRequest -Uri <YourUrl> -Method <Method> -Headers @{ <HeaderName> = <HeaderValue> }


=> invoke-webrequest -uri https://localhost:7266/api/weatherforcast/getData?id=110

=> Invoke-WebRequest -Uri https://localhost:7266/api/weatherforcast -Method Post -Body '{"id": 4, "name": "Ana"}' -ContentType "application/json"

=> invoke-webrequest -uri https://localhost:7266/api/weatherforcast/getData?id=110 -Headers $headers
OR invoke-webrequest -uri https://localhost:7266/api/weatherforcast/getData?id=110 -Headers @{ "lang" = 999 }

=>
# 1. Define the URL with the query string parameter (?id=123)
$url = "http://localhost:5203/WeatherForecast/getData?id=123"

# 2. Define the headers. The 'lang' value goes here.
$headers = @{
    "lang" = 999  # This is the [FromHeader] parameter
    "User-Agent" = "PowerShell Script" # Optional but good practice
}

# 3. Send the GET request
# Invoke-RestMethod automatically parses the JSON response into a PowerShell object
$response = Invoke-RestMethod -Uri $url -Method Get -Headers $headers

# 4. Display the response
$response