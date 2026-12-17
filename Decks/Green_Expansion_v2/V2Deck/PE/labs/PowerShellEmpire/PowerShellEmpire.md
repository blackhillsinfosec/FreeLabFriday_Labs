# PowerShellEmpire

![img](./images/logo-1.jpg)

# Ubuntu and Windows VM

# What is PowerShellEmpire?

`PowerShellEmpire` is the command-and-control (C2) framework used for post-exploatation of Windows host. It runs on Ubuntu with the ability of spawning agents inside Windows host withoute usage of powershell.exe.


## Terminology

>[!IMPORTANT]
>
> What is command-and-control framework? -> A `command-and-control` (C2) server is a central server that an attacker uses to manage `compromised` hosts: the operator queues commands on the server, and agents running on those hosts periodically check in to collect the commands, execute them, and return the results.
>
>What is an agent? -> Agent is a code running on a `compromised` host.
>
>In our example it will look like this:
>
>C2 server -> PowerShellEmpire we ran on Ubuntu
>
>Starkiller -> Just a user interface that sends request to the server
>
>Listeners -> Endpoints on the server that wait for victims to make connection.
>
>Stagers -> Long commmands we are going to create to invoke the connection between compromised host and the listener on our server
>
>Modules -> The scripts you send to agents to actually do things.


The tool is for example capable of opening a  shell from Linux to a Windows host, activating malicious or potentially dangerous commands on windows.

## First opening of the tool

In order to set up the tool after installation you need to past this command and run it:

```bash
./ps-empire server
```

![img](./images/img1-1.png)


The first time when you will be trying to open the tool it would take a long time because of everything setting up.

## Opening Web Interface

`PowerShellEmpire` is using Starkiller Web GUI for running exploits and watching windows host remotely. 

>![NOTE]
>
> What is a GUI? -> A `G`raphical `U`ser `I`nterface (GUI) is a visual representation of a program that makes it easier to use.

Now open your browser to see the GUI by yourself. Click the icon below and wait.

![img](./images/img2-1.png)

When the browser will load, past this inside the search bar:

``` bash
http://127.0.0.1:1337/
```

![img](./images/img3-1.png)

This should load our Starkiller website. Now log in with default credentials that the program provides:

login: 
```bash
empireadmin
```
password:
```bash
password123
```

![img](./images/img4-1.png)

![img](./images/img5.png)

# How can we use this tool for our advantage

The main purpose of this tool is post-exploatation usage. That means we already compromised the target and we want to follow the attack with more in-depth attacks / information gathering. 

`PowerShellEmpire` work by hooking into powershell session with one big command that we can create inside the Starkiller. First we need to create the `listener` so the connection from compromised host would have a reaciver.

## Creating a Listener

In order to create a `Listener` we need to click on the little server-like icon on the left tab of our screen:

![img](./images/img6-2.png)

Afterwards click `create` inside orange button on top-right of the screen.

![img](./images/img7-1.png)

Now inside the `type` you should choose `http` as we want our `Listener` to listen on port 80.

You can choose any name you want for this `Listener`, however for the sake of clarity i choosed simple `http` name.

For `hostname`, there should be `IP` of your `PowerShellEmpire` server. In our case it would be the `IP` if our virtual machine.

![img](./images/img9-1.png)

![img](./images/img10-1.png)

After we set up everything we press `Submit` button in righ-top corner. 

We can check, by clicking the `Listener` button, that it is working properly which is indicated by the `green dot` on the next to the name of our listener. 

![img](./images/img11-1.png)

## Creating a Stager

So if we have a place that is listening for an input from compromised windows host, now it is time to make a connection from this specific machine.

In order to achive it we will produce so called `Stager`. In practice it is a very long command that will make a connection from the inside of a windows host to our C2 server. We will do it by pasting the Stager into `PowerShell`.

First head out to the `Stagers` tab by clicking into the box-like icon:

![img](./images/img12-1.png)

Press the orange `Create` button on the right-top corner:

![img](./images/img13-1.png)

Here choose the type of the Stager as `multi-launcher`.

As  for name it's yours to choose. I choosed `Windows_Stager`.

For `Listener` choose the name of the one we set up previously. In my case it was `http`. You don't need to type it. Just click the correct name for the list.

After all of this click submit at the top-right corner. 

![img](./images/img14-1.png)

## Using the Stager

Like that, our `Stager` has been created. Now what we can see is that we can either save him, or copy him to the clipboard. In order to copy it click the `Safety Pin logo`.

![img](./images/img15-1.png)

Now if we want to make a connection from the Windows `compromised` host to our `C2` server on Ubuntu we need to paste this Stager into `PowerShell`.

### Windows VM actions

So in order to do that first let's get into the `Windows VM`

![img](./images/img16-1.png)

When you will finally land in the desktop click into `PowerShell` icon.

![img](./images/img17-1.png)

Now simply past the command we copied from the `Starkiller`. You can do it via combination of CTR+V keys.

Command we pasted should look similar to this one:

![img](./images/img18-1.png)

Run the command and see how the windows of `PowerShell` dissapears. Let's see if anything in our `Starkiller` WebUI appears that would indicate that the stager worked.

### Linux VM actions

![img](./images/img19-1.png)

We managed  to succesfully open `agent` inside the Windows VM. Let's see what we can do with it. In order to move into the `agent` menu, you need to fist click two chains on the left side of the screen and then the `agents` tabs.

![img](./images/img20-1.png)

![img](./images/img21-1.png)

![img](./images/img22-1.png)

Already from this tab we can gather some interesting data.

The `IP` of the device the agent is hooked on -> `10.10.203.34` (in my case)

The `hostname` of the device the agent is hooked on -> `EC2AMAZ-HGRD9PN` (in my case)

The `username` of the device the agent is hooked on -> `ANTILAB\Administrator` 

We can gather even more by going "inside" the agent tab. Click on the underlined letters under `Name` column.

![img](./images/img23-1.png)

From here we got couple options to choose from in terms of actions we can do on the attacked machine.

## Using agents

### Interactive mode

First we got interactive mode. Inside this we got three options that are `modules`, `shell`, `terminal`.

Let's look at `modules` first. Those are pre actions/commands made by creators. We can run them with very little effort in contrast to `shell`/`terminal` options. 

In order to have some interesting results we will preapre fake `LDAP`, and `SMB` users so we would be able to gather this data via `Starkiller`.

#### Setting up the Vulnerable LDAP / SMB

Copy this command and paste it into the PowerShell Administrator terminal on Windows VM.

![img](./images/img17-1.png)

``` powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
New-Item -ItemType Directory -Path C:\VulnLab -Force | Out-Null
$script = @'
param(
    [ValidateSet(1, 2)][int]$Phase = 1,
    [string]$DomainName   = "vulnlab.local",
    [string]$NetbiosName  = "VULNLAB",
    [string]$DsrmPassword = "DSRM-P@ssw0rd!2026",
    [int]$UsersLimit      = 100
)

$ErrorActionPreference = 'Stop'
$LabDir    = 'C:\VulnLab'
$SelfPath  = Join-Path $LabDir 'Setup-VulnLab.ps1'
$VulnAdPs1 = Join-Path $LabDir 'vulnad.ps1'
$VulnAdUrl = 'https://raw.githubusercontent.com/safebuffer/vulnerable-AD/master/vulnad.ps1'

New-Item -ItemType Directory -Path $LabDir -Force | Out-Null
Start-Transcript -Path (Join-Path $LabDir "setup-phase$Phase.log") -Append | Out-Null

$principal = New-Object Security.Principal.WindowsPrincipal([Security.Principal.WindowsIdentity]::GetCurrent())
if (-not $principal.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Stop-Transcript | Out-Null
    throw "Run this from an elevated PowerShell (right-click > Run as Administrator)."
}

function Invoke-Phase2 {
    Write-Host "`n[Phase 2] Waiting for Active Directory to come up..." -ForegroundColor Cyan
    Import-Module ActiveDirectory
    $deadline = (Get-Date).AddMinutes(10)
    while ($true) {
        try { $dom = Get-ADDomain; break }
        catch {
            if ((Get-Date) -gt $deadline) { throw "Active Directory did not respond within 10 minutes." }
            Start-Sleep -Seconds 10
        }
    }
    Write-Host "Domain $($dom.DNSRoot) is up."

    if (-not (Test-Path $VulnAdPs1)) {
        [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
        Invoke-WebRequest -Uri $VulnAdUrl -OutFile $VulnAdPs1 -UseBasicParsing
    }
    Write-Host "Running Invoke-VulnAD ($UsersLimit users)..." -ForegroundColor Cyan
    $ErrorActionPreference = 'Continue'
    . $VulnAdPs1
    Invoke-VulnAD -UsersLimit $UsersLimit -DomainName $dom.DNSRoot

    Write-Host "Enabling SMBv1..." -ForegroundColor Cyan
    try {
        Install-WindowsFeature FS-SMB1 -ErrorAction Stop | Out-Null
        Set-SmbServerConfiguration -EnableSMB1Protocol $true -Force -ErrorAction Stop
    } catch { Write-Warning "Could not enable SMBv1 on this Windows version (a reboot may be needed): $_" }

    Write-Host "Creating open share \\$env:COMPUTERNAME\Public ..." -ForegroundColor Cyan
    $share = Join-Path $LabDir 'Public'
    New-Item -ItemType Directory -Path $share -Force | Out-Null
    "db_server=sql01`r`ndb_user=svc_sql`r`ndb_pass=Summer2024!" | Set-Content (Join-Path $share 'config.txt')
    icacls $share /grant 'Everyone:(OI)(CI)F' | Out-Null
    if (-not (Get-SmbShare -Name 'Public' -ErrorAction SilentlyContinue)) {
        New-SmbShare -Name 'Public' -Path $share -FullAccess 'Everyone' | Out-Null
    }
    try { Enable-ADAccount -Identity 'Guest' } catch { Write-Warning "Could not enable Guest: $_" }

    Write-Host "Opening firewall ports..." -ForegroundColor Cyan
    Get-NetFirewallRule -DisplayName 'VulnLab *' -ErrorAction SilentlyContinue | Remove-NetFirewallRule
    New-NetFirewallRule -DisplayName 'VulnLab AD TCP' -Direction Inbound -Protocol TCP -Action Allow -Profile Any `
        -LocalPort 53, 88, 135, 139, 389, 445, 464, 636, 3268, 3269, 5985 | Out-Null
    New-NetFirewallRule -DisplayName 'VulnLab AD UDP' -Direction Inbound -Protocol UDP -Action Allow -Profile Any `
        -LocalPort 53, 88, 123, 137, 138, 389, 464 | Out-Null
    New-NetFirewallRule -DisplayName 'VulnLab ICMP' -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow -Profile Any | Out-Null

    $ips = (Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -notlike '127.*' -and $_.IPAddress -notlike '169.254.*' }).IPAddress
    $ip  = $ips | Select-Object -First 1
}

if ($Phase -eq 1) {
    $os = Get-CimInstance Win32_OperatingSystem
    if ($os.ProductType -eq 1) {
        Stop-Transcript | Out-Null
        throw "This is a client edition ($($os.Caption)). A domain controller needs Windows Server - install the free Windows Server 2019/2022 evaluation in this VM."
    }

    if ($PSCommandPath -and ($PSCommandPath -ne $SelfPath)) { Copy-Item -Path $PSCommandPath -Destination $SelfPath -Force }

    Write-Host "Downloading Vulnerable-AD..." -ForegroundColor Cyan
    [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
    Invoke-WebRequest -Uri $VulnAdUrl -OutFile $VulnAdPs1 -UseBasicParsing

    if ($os.ProductType -eq 2) {
        Write-Host "This server is already a domain controller - skipping straight to phase 2."
        Invoke-Phase2
    }
    else {
        Write-Host "[Phase 1] Installing AD DS role..." -ForegroundColor Cyan
        Install-WindowsFeature AD-Domain-Services -IncludeManagementTools | Out-Null

        $cmd = "powershell.exe -NoProfile -ExecutionPolicy Bypass -NoExit -File `"$SelfPath`" -Phase 2 -UsersLimit $UsersLimit"
        New-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce' -Name 'VulnLabPhase2' `
            -Value $cmd -PropertyType String -Force | Out-Null

        Write-Host "[Phase 1] Promoting to domain controller for $DomainName ..." -ForegroundColor Cyan
        Import-Module ADDSDeployment
        Install-ADDSForest -DomainName $DomainName -DomainNetbiosName $NetbiosName -InstallDns `
            -SafeModeAdministratorPassword (ConvertTo-SecureString $DsrmPassword -AsPlainText -Force) `
            -NoRebootOnCompletion -Force -WarningAction SilentlyContinue | Out-Null

        Write-Host "`nPromotion done. Rebooting in 15 seconds." -ForegroundColor Yellow
        Write-Host "After reboot, log in as $NetbiosName\Administrator (same password as before). Phase 2 starts by itself." -ForegroundColor Yellow
        Stop-Transcript | Out-Null
        Start-Sleep -Seconds 15
        Restart-Computer -Force
        return
    }
}
else {
    Invoke-Phase2
}

Stop-Transcript | Out-Null
'@
Set-Content -Path C:\VulnLab\Setup-VulnLab.ps1 -Value $script -Encoding UTF8
& C:\VulnLab\Setup-VulnLab.ps1
```

Installing and running the `Vulnerable-AD` would take not a lot of time. 

After installing let's use our `modules`.

Let's use `bof_situational_awareness_ldapsearch` to get names of people that are inside `AD` or even more advanced data.

>[!NOTE]
>
>What is `AD`? -> `A`ctive `D`irectory (`AD`) is a directory service for Windows networks. It is a central database of users, computers, groups, and other objects, hosted on servers called domain controllers. It handles sign-in (authentication), access rights (authorization), and central configuration (Group Policy) across all machines joined to the domain.
>
> What is Domain? -> A domain is a logical group of users, computers and other objects that share one `Active Directory` database and are managed by the same domain controllers. It acts as a security and administrative boundary: one set of accounts, one set of policies. For example, our domain is `antilab.lan`.
>
> What is a `Domain Controller`? -> A `D`omain `C`ontroller (`DC`) is a server that hosts the `Active Directory` database and runs its core services. It authenticates users and computers when they sign in, answers directory queries (`LDAP`), and hands out Group Policy to `domain`-joined machines.

#### Using the `bof_situational_awareness_ldapsearch` module

In order to do that you can just enter '`LDAP`' inside the searching bar for modules and our target model should pop-up. Click it.

![img](./images/img25-1.png)

![img](./images/img26.png)

Here we have the panel of this specific model we choosed. As we read the description we can see that this will enumarate the `LDAP` users using raw `LDAP` filters, without touching the disk.

We can also tick three checkboxes here. 

![img](./images/img26-1.png)

`Ignore Admin Check` -> Normally running the agent in unelevated powershell will prompt in Starkiller not letting this module on the Windows VM. However by setting the `Ignore Admin Check` button Starkiller will send the module anyways.

`Ignore Language Version Check` -> `Modules` can also set a minimum language version, such as `PowerShell 5` or a certain `.NET` or `Python` version. `Empire` compares that against the version the `agent` reported when it checked in, and blocks the task if the `agent` is too old. Ticking this skips the comparison.

`Run as Background Job` -> Normally the `agent` runs a `module` in the foreground. It's busy until the `module` finishes and only then sends back the output. With this ticked, the `module` runs as a separate job on the `agent`. The `agent` stays responsive, so you can send it other tasks while the job runs. You can watch or stop the job, and see its output, in the `Jobs` tab.

In our case we won't be running any of those for this example.

So in order to run our module click orange button `Submit` on the bottom of the web.

![img](./images/img27-1.png)

The output of the choosed `module` will be shown inside the `Tasks` tab. After clicking on it the whole command that was used will be shown + the results of it. From here we can gather the info from `Vulnerable-AD`. Let's look for some users that we managed to gather with this `module`.

![img](./images/img28-1.png)

![img](./images/img29-1.png)

Here we have informations that are confirming our previous findings. 

`DC` name -> `antilab`
`Hostname` of the attacked machine -> `EC2AMAZ-HGRD9PN`

![img](./images/img30-1.png)

First person we found from `Vulnerable-AD`. This is the information we gathered with usage of this `module`:

Name of an indiviual -> `Anastassia Norah`

The `SID` of this specific person -> `S-1-5-21-3801187064-2891317116-109978240-6104`

`sAMAccountName` ->  `anastassia.norah`

`userPrincipalName` -> Anastassia.Norah@antilab.lan


>[!IMPORTANT]
>
> What is `SID`? -> `Security Identifier `(`SID`) is immutable value assigned to every security principal — users, groups, and computers — when it is created
>
> What `sAMAccountName`? -> it is account logon name or the user object is stored
>
> What is `userPrincipalName`? -> is an email-style logon name for a user in Active Directory,

We could scroll even further to see much more data that `Starkiller` gathered. 

#### Using the `powershell_trollsploit_message` module

There are a lot of modules you can use. Am gonna show one more. This one will make that a fake pop-up screen will appear with the message we want inside. 

In order to get into the `configuration` section of this module you need to first type the name of it down. Type "troll" inside the searching bar and look for `powershell_trollsploit_message` name. When you see it, click it.

![img](./images/img31-1.png)

After clicking it we can see that there is the description of the module. More importantly there is a box where we can enter whatever we want inside the pop-up message. 

Why is it so powerful? We can for example use the fear of the unaware user to enter the website we prepared earlier for getting credentials (this is an example, we didn't preapre any fake website earlier). This example here works only if the user will do the following steps that we provided.

In this example i will preapre fake warning about the need of reseting the password on gmail account.

`MsgText`: Reset the Gmail credentials before anyone would use your account. Enter  this into your browser: gmail_reset.com

`Title`: Your Gmail account has been hacked.

![img](./images/img33-1.png)

After clicking submit, go into the `windows VM` and see the results.

![img](./images/img34-1.png)

The pop-up windows appear. With this method we can gather even more valuable data. 

#### Shell mode

Another interesting feature of an agent is `shell` mode. This is just basic shell we established with our agent. It will take basic commands like Windows would do. Let's try with some basic one's. In order to run them just enter them in the terminal.

![img](./images/img35-1.png)


#### LS COMMAND

![img](./images/img36-1.png)

>[!IMPORTANT]
>
> `LS` command is used for listing the directory that the terminal is currently on. So in our case the `LS` listed out the `C:\Users\Administrator` directory. On windows you will use DIR more often than `LS`, however the usage is the same.

#### PING COMMAND

![img](./images/img37-1.png)

>[!IMPORTANT]
>
> Ping command is used for checking connectivity with specific host. If there is a connection, we would see the `Reply` packets. In our case we tasted it with Google DNS as a target.

#### Terminal mode

This mode works the same way as `interactive` mode, however it works inside the terminal instead of clicking `modules`. Keeping this in mind, we can use the `Starkiller` one's as we will see in a moment.

In order to see every command we can use in this mode type `help` inside the terminal.

![img](./images/img38-1.png)

![img](./images/img39-1.png)

#### Using a module via terminal mode

Let's use the module called `powershell_situational_awareness_host_vm_detection`. This module checks if the windows we are attacking is inside virtual enviroment or not. As we know, in our case we should get positive results.

Let's type inside `usemodule powershell_situational_awareness_host_vm_detection` inside the terminal mode. After this click `enter`.

``` bash
usemodule powershell_situational_awareness_host_vm_detection
```

![img](./images/img40-1.png)

After moving to the `Tasks` section we can observe the output of our module.

![img](./images/img40-1.png)

We successfully observed that the Windows we are attacking is indeed a virtual machine.

### Using the File Browser

In the section  called `File Browser `you can scroll through the files like you would inside normal `File Explorer`.

![img](./images/img41-1.png)

With this in mind let's find our `Desktop` with `File Browser`. In order to move through folders you need to `click` on them.

C:\ -> Users -> Administrator -> `Desktop`

![img](./images/img42-1.png)

We successfully managed to get into Desktop of an `Administrator`.

## Short summary

I only did scratch the surface of the terrific capabilities of the `PowerShellEmpire`. The tool is hugely powerful and interesting with tons of modules you can use and information you can gather it. I encourage you to play even more with it.

## Short test 

**1. What is the `Listener` in `PowerShellEmpire`?**

<details><summary>A) The command we put inside the `PowerShell` of attacked `Windows` host in order to get an access.</summary>❌ Wrong.</details>
<details><summary>B) A proccess that allows us to get the connection from the compromised host.</summary>✅ Correct.</details>
<details><summary>C) A `C2` server that is sending the commands to the compromised host.</summary>❌ Wrong.</details>
<details><summary>D) A random open port.</summary>❌ Wrong.</details><br>


**2. Under which column inside the `Agents` tab we are going to see the output of sended `modules`?**

<details><summary>A) Interact</summary>❌ Wrong.</details>
<details><summary>B) Status</summary>❌ Wrong.</details>
<details><summary>C) Jobs</summary>❌ Wrong.</details>
<details><summary>D) Tasks</summary>✅ Correct.</details><br>



**3. What is a `Stager`?**

<details><summary>A) The payload that will send the connection back to our `Listener` at `PowerShellEmprire`.</summary>✅ Correct.</details>
<details><summary>B) The payload that will make the `PowerShellEmpire` enumerate user's desktop.</summary>❌ Wrong.</details>
<details><summary>C) The payload that will make the `PowerShellEmpire` get the current Domain.</summary>❌ Wrong.</details>
<details><summary>D) The payload that will reboot the user's machine.</summary>❌ Wrong.</details>


## Finished?

[Go back to reading about 'Cleartext Passwords in Files'](https://github.com/blackhillsinfosec/FreeLabFriday_Labs/blob/main/Decks/Green_Expansion_v2/V2Deck/PE/Cleartext_Passwords_in_Files.md)

[Go back to reading about 'Access Token Manipulation'](https://github.com/blackhillsinfosec/FreeLabFriday_Labs/blob/main/Decks/Green_Expansion_v2/V2Deck/PE/Access_Token_Manipulation.md)




















































