Powershell

-Processes
Get-WmiObject -ComputerName \\WA0423AM092271 Win32_Process  -Filter "name = 'MSI$'"
Get-WmiObject -computername WA0423AM092271 -Class win32_process -Property name,ProcessId 

-Products
Get-WmiObject -computername TX8724AM097005 -Class Win32_Product | select Name | Where-Object { $_.Name -match "Symantec" }
Get-WmiObject  -computername WA0423AM049475 -Class Win32_Product | Sort-Object -Property State,Version | Format-Table -Property Name,Version -AutoSize -Wrap

-Service
Get-WmiObject -Class Win32_Service -Filter "Name='A'"

-Serial number
Get-Wmiobject -computername WA0423AM014608 -class win32_bios

-Find software
Get-WmiObject -ComputerName WA0423AM094217 -Class Win32_BIOS,Win32_Product | Where-Object { $_.Name -match "Office" }

-Find software
Get-WmiObject -ComputerName WA0423AM094217 -Class Win32_Product | Out-File c:\Options\INstalledSoftware.txt

-Get system MFG information
Get-WmiObject Win32_Computersystem -ComputerName WA0423AM014608

-Get last logon user
Get-ADUser $userName | Get-ADObject -Properties lastLogon 

-Get last logon machine
Get-ADComputer -Identity WA0423AM049478 -Properties * | FT Name, LastLogonDate

-Last logon user
Get-ADUserLastLogon -UserName SaraDavis

Find machine
Get-ADComputer -Filter 'Name -like "*MWS-FP10"' -Properties IPv4Address | Format-table Name,DNSHostName,IPv4Address -A | Out-File -filepath C:\Share\Powershell\FSList.txt

Get user email
Get-ADUser -Filter * -SearchBase “OU=WA-00423,OU=US,OU=NA,DC=fincoad,DC=com” -Properties mail | Select-Object -ExpandProperty mail

Get users in OU
Get-ADUser -Filter * -SearchBase “OU=WA-00423,OU=US,OU=NA,DC=fincoad,DC=com” | Select Name,email | Out-File -filepath C:\Share\WA0423User.txt

Get-ADUser -identity rr605662 | Select Name,Title,StreetAddress,City,State,EmailAddress

Get-ADUser -identity rr605662 -Properties Name,Title,StreetAddress,City,State,EmailAddress

Get product Activation
Get-ADComputer -Identity AZ0151AM094142 -Class Win32_Product | Where-Object { $_.Name -match "2013" } | Get-CimInstance SoftwareLicensingProduct -Filter "Description LIKE '%KMSCLIENT%'" | select ID, Description, LicenseStatus, Name, GenuineStatus

Get-ChildItem "\\WA0423AM024526\c$\Users" | SOrt-Object LastWriteTime -Descending | Select-Object Name, LastWriteTime -first 1


fwpaxd-utlp02


Get remote MAC address
Get-ADComputer -Identity WA0423AM02379 | Get-NetAdapterAdvancedProperty -Identity WA0423AM02379 -Name "*"

Get-WmiObject -ComputerName WA0423AM02379 win32_networkadapterconfiguration | select description, macaddress
Get-WmiObject -Class Win32_NetworkAdapterConfiguration -ComputerName WA0423AM02379 | Where-Object { $_.Descriptiom -like "Wi-Fi" }


User group membership

Get-ADPrincipalGroupMembership rr605861 | select name

Physical memory
Get-CimInstance Win32_PhysicalMemory

Wifi profile search
NETSH -r hostname WLAN SHOW PROFIL

Remove 
netsh -r hostname wlan delete profile name="Green"