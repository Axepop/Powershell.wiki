Powershell

-Processes

Get-WmiObject -ComputerName [MachineName] Win32_Process  -Filter "name = 'MSI$'"
Get-WmiObject -computername [MachineName] -Class win32_process -Property name,ProcessId 

-Products

Get-WmiObject -computername [MachineName] -Class Win32_Product | select Name | Where-Object { $_.Name -match "Symantec" }
Get-WmiObject  -computername [MachineName] -Class Win32_Product | Sort-Object -Property State,Version | Format-Table -Property Name,Version -AutoSize -Wrap

-Service

Get-WmiObject -Class Win32_Service -Filter "Name='A'"

-Serial number

Get-Wmiobject -computername [MachineName] -class win32_bios

-Find software

Get-WmiObject -ComputerName [MachineName] -Class Win32_BIOS,Win32_Product | Where-Object { $_.Name -match "Office" }


-Find software

Get-WmiObject -ComputerName [MachineName] -Class Win32_Product | Out-File c:\Options\InstalledSoftware.txt


-Get system MFG information

Get-WmiObject Win32_Computersystem -ComputerName [MachineName]


-Get last logon user

Get-ADUser $userName | Get-ADObject -Properties lastLogon 


-Get last logon machine

Get-ADComputer -Identity [MachineName] -Properties * | FT Name, LastLogonDate


-Last logon user

Get-ADUserLastLogon -UserName SaraDavis


-Find machine

Get-ADComputer -Filter 'Name -like "*MWS-FP10"' -Properties IPv4Address | Format-table Name,DNSHostName,IPv4Address -A | Out-File -filepath C:\Share\Powershell\FSList.txt


-Get user email

Get-ADUser -Filter * -SearchBase “OU=[SiteName],OU=US,OU=NA,DC=[Domain],DC=com” -Properties mail | Select-Object -ExpandProperty mail


-Get users in OU

Get-ADUser -Filter * -SearchBase “OU=[OUName],OU=US,OU=NA,DC=[Domain],DC=com” | Select Name,email | Out-File -filepath C:\Share\[Domain]User.txt


Get-ADUser -identity [ADUserName] | Select Name,Title,StreetAddress,City,State,EmailAddress

Get-ADUser -identity [ADUserName] -Properties Name,Title,StreetAddress,City,State,EmailAddress

Get product Activation
Get-ADComputer -Identity [MachineName] -Class Win32_Product | Where-Object { $_.Name -match "2013" } | Get-CimInstance SoftwareLicensingProduct -Filter "Description LIKE '%KMSCLIENT%'" | select ID, Description, LicenseStatus, Name, GenuineStatus

Get-ChildItem "\\[MachineName]\c$\Users" | Sort-Object LastWriteTime -Descending | Select-Object Name, LastWriteTime -first 1



-Get remote MAC address

Get-ADComputer -Identity [MachineName] | Get-NetAdapterAdvancedProperty -Identity [MachineName] -Name "*"

Get-WmiObject -ComputerName [MachineName] win32_networkadapterconfiguration | select description, macaddress
Get-WmiObject -Class Win32_NetworkAdapterConfiguration -ComputerName [MachineName] | Where-Object { $_.Descriptiom -like "Wi-Fi" }


User group membership

Get-ADPrincipalGroupMembership rr605861 | select name

Physical memory
Get-CimInstance Win32_PhysicalMemory

Wifi profile search
NETSH -r hostname WLAN SHOW PROFIL

Remove 
netsh -r hostname wlan delete profile name="Green"