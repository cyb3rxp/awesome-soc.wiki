# Previous Powershell modules version clean-up command

To be run as admin, from a CMD (eg. with a scheduled task):

`powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "& { if (-not (Get-Command Uninstall-Module -EA SilentlyContinue)) { Import-Module PowerShellGet -Force -EA SilentlyContinue }; Get-Module -ListAvailable | Group-Object Name | ForEach-Object { $n=$_.Name; $v=$_.Group | Sort-Object Version -Desc; if ($v.Count -gt 1) { $v | Select -Skip 1 | Uninstall-Module -Force -EA SilentlyContinue;  Write-Output \"Cleaned $name : kept v$($versions[0].Version), deleted $($versions.Count-1) previous version(s)\" } } }"`