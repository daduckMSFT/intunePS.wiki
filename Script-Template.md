# Basics in every script

Every script that I write based off of the material here will always have the below snip of code at the top of the file. 
* It requires that the user is running it in an elevated prompt
* It ensures they can install the needed cmdlets (we **also **check if they're installed) 
* We connect to MS Graph.

There are (4) functions used. [Click here to skip ahead to those...](#function-breakdown)

```powershell
<# Script basis here (first 4 functions + calling the CheckIfModuleInstalled and ConnectToGraph functions 
You can find the template and explanation for this here: https://github.com/daduckMSFT/intunePS/wiki/Script-Template #>

# Basic function that checks if the user is in the administrator group. Warns and stops if the user is not. Sets the global "isAdmin" variable to "true" if admin. 
function CheckIfAdmin {
    if (-NOT ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator")) {
        Write-Warning "You are not running this as local administrator. Run it again in an elevated prompt." ; break }
    else {
        $global:isAdmin = "true" }
}

<# CheckModuleInstalled is a function that verifies if the  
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
    Write-Host "`n========================================================================================"
    Write-Host "========================================================================================`n"
}

Clear-Host

<# Check if the Intune Module is installed, and if not, prompt to install it
    If the module is NOT installed, we check if the user is an admin. If they are we prompt them to install it. 
    If not, we exit the script when the CheckIfAdmin function finds this.  #>
    CheckModuleInstalled

<# Connect to the Microsoft Graph service 
    This calls the ConnectToGraph function #>
    ConnectToGraph
```

## Function breakdown

There are (4) functions that I have here. 
1. [CheckIfAdmin](#checkifadmin) -- This checks if the user is a local admin. CheckModuleInstalled depends on this. 
2. [CheckModuleInstalled](#checkmoduleinstalled) -- Validates if the user has the required PowerShell modules installed, and allows them to install them if it is running in an elevated session. 
3. [ConnectToGraph](#connecttograph) -- Connects to Microsoft Graph, displays who you connected as, and your tenant ID.
4. [SpacingBars](#spacingbars) -- Simply creates a nice looking set of "bars" to help separate content to make it easy to read. 

### CheckIfAdmin

[Back to functions](#functions-overview)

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
If it is not, the Write-Warning runs that tells them to elevate. The "break" then terminates the script. This means any time the script is called, if they are not an admin, it will boot them out.

**This is why it is called in the `else` in the `CheckModuleInstalled` function**

If the session is elevated, then it sets the global variable `$global:isAdmin` to "true"

*This variable is used in the `CheckModuleInstalled` function we look at next.*

### CheckModuleInstalled

[Back to functions](#functions-overview)

This works in the following order: 
1. It first simply checks and sees if the `Microsoft.Graph.Intune` module is installed and available. If so, it simply proceeds and nothing else in the function is executed.  
2. If it is NOT found, it will prompt the user to install it. 
If they answer yes, we call the `CheckIfAdmin` function to set the global variable `$global:isAdmin` to true. This process is silent if it's already an admin.
3. It then performs an `if` check - if the value of `$global:isAdmin` is true (*`CheckIfAdmin` function called sets it to true if they are*), then it will attempt to install the module and tell the user. This is done with the below snip: 

```powershell
                try {
                    Write-Host "Installing the Microsoft.Graph.Intune Module"
                    Write-Warning "This could take some time, possibly even a few minutes"
                    Install-Module Microsoft.Graph.Intune }
                catch {
                    Write-Warning "Installing the module failed, please try manually running`n    Install-Module -Name Microsoft.Graph.Intune`n`nin an elevated prompt" }
                }
```

4. If the installation of the module succeeds, it exits. If it throws an error (or fails), it goes to the "catch", which tells the user the command to install it manually. 

5. Following this, there is a second `else` seen here: 

```powershell
            else {
                CheckIfAdmin }
```

This one is simply if the value is NOT true (aka, null, etc) then it calls the `CheckIfAdmin` function - which then ends the script and tells them to elevate.
 
![](https://raw.githubusercontent.com/daduckMSFT/intunePS/master/images/wiki/script-templates/yes-install-module-noadmin.png)

Lastly, the final `else` is a prompt that comes up if they enter anything other than "yes" (aka, no) when asked if they want to install it. It then ends the script. 

![](https://raw.githubusercontent.com/daduckMSFT/intunePS/master/images/wiki/script-templates/no-install-module.png)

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

Ideally, if someone was running it for the first time, it would look like this: 
1. You execute the script. 
2. You are told that you do not have the Module installed.
3. You enter **yes** when asked to install it
4. It installs the module and begins to connect. 

This flow is seen here: 

![](https://raw.githubusercontent.com/daduckMSFT/intunePS/master/images/wiki/script-templates/install-modules-success-connecting.png)

### ConnectToGraph

[Back to functions](#functions-overview)

This function is a bit more simple, but I tried to make it fairly redundant. 

1. It is based off of a [try-catch loop](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_try_catch_finally?view=powershell-7). This means it will run the first portion in the "try" when it's called. If it fails, it will run the "catch"
2. When it's called, it will call the `Connect-MSGraph -Quiet` command. 
3. If it **fails**, it will simply show "Connecting failed, please try again" and terminate the script. 
4. If it **succeeds**, it will initiate global variables. These are used to define (and show) the user who they have connected as (in the form of their UPN) and also provide the TenantId.
5. It will then clear the screen, and display something like this (calling the final function, `SpacingBars`)

![](https://raw.githubusercontent.com/daduckMSFT/intunePS/master/images/wiki/script-templates/ConnectMsGraph-Success-Output.png)

```powershell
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
```

### SpacingBars

[Back to functions](#functions-overview)

These are simple "bars" or "dividers" that I like to call them that simply add a line break, some equal signs, then another line break. It helps keep the output in the script readable. 

```powershell
function SpacingBars {
    Write-Host "`n========================================================================================"
    Write-Host "========================================================================================`n"
}
```

![](https://raw.githubusercontent.com/daduckMSFT/intunePS/master/images/wiki/script-templates/completed-spacingbars-shown.png)