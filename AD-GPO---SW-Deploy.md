# Main Overview 
This lab is a rather small one compared to the others we have done in the past, throughout this lab we made a new OU and learned how to organize it through a powershell prompt. We made a GPO and input an MSI inside of it that we could connect to from our wks01 machines. Other then that the only thing we really did was gpupdate /force with the wks machine which took the PuTTY installation from the GPO we created and had it download PuTTY from the pgo after this we tested some logs and we finished right there. 

# Troubleshooting / Problems that Occurred 
- Overall this lab did not end up causing me all too many problems, the only real thing that I had to troubleshoot throughout it was during the last deliverable when we set up the GPO to download PuTTY and used it on WKS01 whenever I did gpupdate /force it would work but PuTTY would not end up getting downloaded. To 
- To fix this issue the only thing that I actually ended up having to do was go back into Group Policy Management Editor where I added the Software Installation and I realized that even though I added the software installation as the PuTTY msi it was not the one network shared so I changed that and then everything worked just fine 

# Notes on How Everything Was Done 
## Creating an OU via powershell
>     New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=jeffrey,DC=local"

## Deleting an OU via powershell
>     Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=jeffrey,DC=local" -ProtectedFromAccidentalDeletion $false
>     Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=jeffrey,DC=local" -Recursive
- You may be able to get by with only the second command but most OU's created will be protected from being accidentally deleted so the first command might be needed to lift this permission 

## Moving Items to a new OU 
>     Move-ADObject -Identity "CN=WKS01-jeffrey,CN=Computers,DC=jeffrey,DC=local" -TargetPath "OU=Software Deploy,DC=jeffrey,DC=local"
>     Move-ADObject -Identity "CN=jeffrey.hill,CN=Users,DC=jeffrey,DC=local" -TargetPath "OU=Software Deploy,DC=jeffrey,DC=local"

## Searching the Event Log using Powershell 
>     Get-WinEvent -LogName System | Where-Object { $_.ProviderName -eq "Microsoft-Windows-GroupPolicy" -and $_.Message -like "*PuTTY*" } | Select-Object -First 1