Run Powershell
```
install-Module ExchangeOnlineManagement -scope currentuser

Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

Import-Module ExchangeOnlineManagement

Connect-ExchangeOnline (Connect-ExchangeOnline -UserPrincipalName {E-Mail address})
```