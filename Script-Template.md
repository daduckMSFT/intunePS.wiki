# Basics in every script

Every script that I write based off of the material here will always have the below snip of code at the top.
* This requires that the user is running it in an elevated prompt
* This ensures they can install the needed cmdlets (we also check if they're installed) 
* We connect to MS Graph using the required cmdlets, and provide some nice visuals on this. 

There is also a function in here that simply adds some nice visual "spacing bars" - thus, "SpacingBars"

More on these below the code block ;) 

```powershell

<# CheckModuleInstalled is a function that does a few things: 
    1. Checks if the Intune Graph module is installed. If it is, things continue as expected.
    2. If it is not installed, it tells the user that it isn't and prompts them to install it. 
            The input should be yes, or no, or y/n. It is not case sensitive. 
    3a. If they did not enter a "yes" input, then it tells them that they must have it installed to continue and exits the script. 
    3b. If they enter yes, then it will call the later "CheckIfAdmin" function. This function sets a variable - $global:isAdmin to TRUE if it is running as a local admin. 
            If this value is true, it simply  
    #>
function CheckModuleInstalled {
    if (Get-Module -ListAvailable -Name Microsoft.Graph.Intune) {
        Write-Host "Intune PowerShell SDK Module found, proceeding with script...`n"
    }

    else {
        Write-Warning "Intune PowerShell SDK Module not installed."
        $InstallYesNo = Read-Host "Would you like to install it? Yes/No"

        if($InstallYesNo -like "Yes" -or $InstallYesNo -like "Y") {
            CheckIfAdmin
            if ($global:isAdmin -eq "true") {
                try {
                    Write-Host "Installing the Microsoft.Graph.Intune Module"
                    Write-Warning "This could take some time, possibly even a few minutes"
                    Install-Module Microsoft.Graph.Intune }
                catch {
                    Write-Warning "Installing the module failed, please try manually running`n    Install-Module -Name Microsoft.Graph.Intune`n`nin an elevated prompt" }
                }
            else {
                CheckIfAdmin }
        } else {
            Write-Warning "You must have the Intune PowerShell SDK Module installed to continue."; break }
    }
}

# Basic function that checks if the user is in the administrator group. Warns and stops if the user is not. Sets the global "isAdmin" variable to "true" if admin. 
function CheckIfAdmin {
    if (-NOT ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator")) {
        Write-Warning "You are not running this as local administrator. Run it again in an elevated prompt." ; break }
    else {
        $global:isAdmin = "true" }
}

function ConnectToGraph {
    try {
        Write-Host "Connecting to Microsoft Graph... please login using the appropriate account."  -ForegroundColor White -BackgroundColor Black
        Write-Host "If you have previously connected in this window, it will use those cached credentials.`n`n" -ForegroundColor Red -BackgroundColor Black;
        Connect-MSGraph -Quiet } 
    catch {
        Write-Warning "Connecting failed, please try again."; break; }
        
        $global:connectedUser = (Connect-MSGraph).UPN
        $global:connectedTenantId = (Connect-MSGraph).TenantId

        Clear-Host
        Write-Host "Hello " -NoNewline; Write-Host "$global:connectedUser" -ForegroundColor White -BackgroundColor DarkMagenta -NoNewline; Write-Host "!`n"
        Write-Host "You have connected to the directory with the ID of:" $global:connectedTenantId
        SpacingBars
}

function SpacingBars {
    Write-Host "`n========================================================================================" -ForegroundColor White
    Write-Host "========================================================================================`n" -ForegroundColor White
}

Clear-Host

<# Check if the Intune Module is installed, and if not, prompt to install it
    If the module is NOT installed, we check if the user is an admin. If they are we prompt them to install it. 
    If not, we exit the script when the CheckIfAdmin function finds this.  #>
    CheckModuleInstalled

<# Connect to the Microsoft Graph service 
    This calls the ConnectToGraph function at the start #>
    ConnectToGraph
```

## Function breakdown

There are (4) functions that I have here. 
1. CheckIfAdmin
1. This checks if the user is a local admin. CheckModuleInstalled depends on this. 
2. CheckModuleInstalled
2. Validates if the user has the required PowerShell modules installed, and allows them to install them if it is running in an elevated session. 
3. ConnectToGraph
3. Connects to Microsoft Graph, displays who you connected as, and your tenant ID.
4. SpacingBars
4. Simply creates a nice looking set of "bars" to help separate content to make it easy to read. 

### CheckIfAdmin
```powershell
# Basic function that hecks if the user is in the administrator group. Warns and stops if the user is not. Sets the global "isAdmin" variable to "true" if admin. 
function CheckIfAdmin {
    if (-NOT ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator")) {
        Write-Warning "You are not running this as local administrator. Run it again in an elevated prompt." ; break }
    else {
        $global:isAdmin = "true" }
}
```

This one will evaluate if the current session is running as an Administrator. 
If it is not, the Write-Warning runs that tells them to elevate. The "break" then terminates the script. 

If it is, then it simply sets the global variable `$global:isAdmin` to "true"

*This variable is used in the `CheckModuleInstalled` function we look at next.*

### CheckModuleInstalled

```powershell
function CheckModuleInstalled {
    if (Get-Module -ListAvailable -Name Microsoft.Graph.Intune) {
        Write-Host "Intune PowerShell SDK Module found, proceeding with script...`n"
    }

    else {
        Write-Warning "Intune PowerShell SDK Module not installed."
        $InstallYesNo = Read-Host "Would you like to install it? Yes/No"

        if($InstallYesNo -like "Yes" -or $InstallYesNo -like "Y") {
            CheckIfAdmin
            if ($global:isAdmin -eq "true") {
                try {
                    Write-Host "Installing the Microsoft.Graph.Intune Module"
                    Write-Warning "This could take some time, possibly even a few minutes"
                    Install-Module Microsoft.Graph.Intune }
                catch {
                    Write-Warning "Installing the module failed, please try manually running`n    Install-Module -Name Microsoft.Graph.Intune`n`nin an elevated prompt" }
                }
            else {
                CheckIfAdmin }
        } else {
            Write-Warning "You must have the Intune PowerShell SDK Module installed to continue."; break }
    }
}
```

This works in the following order: 
1. It first simply checks and sees if the Microsoft.Graph.Intune module is installed and available. If so, it simply proceeds and nothing else in the function is executed.  
2. If it is NOT found, it will prompt the user to install it. 
If they answer yes, we call the "CheckIfAdmin" function 