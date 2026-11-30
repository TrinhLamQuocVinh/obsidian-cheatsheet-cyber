## Installation Requirements
#### Software Requirements
|   |
|---|
|Windows 10 Version 2004|
|Windows 10 SDK Version 2004|
|Visual Studio 2019 with the UWP, .NET desktop, and Azure workflows enabled and also includes the Windows Template Studio extension|
|Visual Studio Code|
|Windows Subsystem for Linux with Ubuntu installed|
|Developer mode enabled|
## Chocolatey Package Manager
#### Chocolatey

```powershell
PS C:\htb> Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

```powershell
PS C:\htb> choco upgrade chocolatey -y
```

```powershell
PS C:\htb> choco info vscode
```

```powershell
PS C:\htb> choco install python vscode git wsl2 openssh openvpn
```
## Windows Terminal

![](Windows-20261006-112320.png)

```powershell
PS C:\htb> choco install microsoft-windows-terminal
```
## Windows Subsystem for Linux 2
#### Chocolatey - WSL2

```powershell
PS C:\htb> choco install WSL2
```

Once WSL is installed, we can add the Linux platform of our choice. The most common one to find is Ubuntu on the Microsoft store. Current Linux distributions supported for WSL are but not limited to:

- [Ubuntu](https://www.microsoft.com/store/apps/9pjn388hp8c9) [18.04 LTS](https://www.microsoft.com/store/apps/9N9TNGVNDL3Q), [20.04 LTS](https://www.microsoft.com/store/apps/9n6svws3rx71), and [24.04 LTS](https://apps.microsoft.com/detail/9nz3klhxdjp5)
- [openSUSE Leap 15.1](https://www.microsoft.com/store/apps/9NJFZK00FGKV)
- [SUSE Linux Enterprise Server 12 SP5](https://www.microsoft.com/store/apps/9MZ3D1TRP8T1) and [15 SP1](https://www.microsoft.com/store/apps/9PN498VPMF3Z)
- [Kali Linux](https://www.microsoft.com/store/apps/9PKR34TNCV07)
- [Debian GNU/Linux](https://www.microsoft.com/store/apps/9MSVKQC78PK6)
- [Fedora Remix for WSL](https://www.microsoft.com/store/apps/9n6gdm4k2hnc)
- [Pengwin](https://www.microsoft.com/store/apps/9NV1GV1PXZ6P) and [Pengwin Enterprise](https://www.microsoft.com/store/apps/9N8LP0X93VCP)
- [Alpine WSL](https://www.microsoft.com/store/apps/9p804crf0395)

To install the distribution of our choice, just click the link above, and it will take us to the Microsoft Store page for the distro. Once we have it installed, we need to open a PowerShell prompt and type `bash`.

![](Windows-20261006-112402.png)
## Security Configurations and Defender Modifications
#### Windows Defender Exemptions for the Tools' Folders.

- `C:\Users\your user here\AppData\Local\Temp\chocolatey\`
- `C:\Users\your user here\Documents\git-repos\`
- `C:\Users\your user here\Documents\scripts\`
#### Adding Exclusions

```powershell
PS C:\htb> Add-MpPreference -ExclusionPath "C:\Users\your user here\AppData\Local\Temp\chocolatey\"
```
## Tool Install Automation
#### Choco Build Script

```sh
# Choco build script

write-host "*** Initial app install for core tools and packages. ***"

write-host "*** Configuring chocolatey ***"
choco feature enable -n allowGlobalConfirmation

write-host "*** Beginning install, go grab a coffee. ***"
choco upgrade wsl2 python git vscode openssh openvpn netcat nmap wireshark burp-suite-free-edition heidisql sysinternals putty golang neo4j-community openjdk

write-host "*** Build complete, restoring GlobalConfirmation policy. ***"
choco feature disable -n allowGlobalConfirmation
```
#### Git Clone

```powershell
PS C:\htb> git clone https://github.com/dafthack/DomainPasswordSpray.git

PS C:\Users\demonstrator\Documents\scripts> ls

PS C:\Users\demonstrator\Documents\scripts> cd .\DomainPasswordSpray\ 

PS C:\Users\demonstrator\Documents\scripts\DomainPasswordSpray> ls
```
## Testing VMs

Tools that can be used to install older versions of Windows:

- [Chocolatey](https://community.chocolatey.org/)
- [MediaCreationTool.bat](https://gist.github.com/AveYo/c74dc774a8fb81a332b5d65613187b15)
- [Microsoft Windows and Office ISO Download Tool](https://www.heidoc.net/joomla/technology-science/microsoft/67-microsoft-windows-and-office-iso-download-tool%EF%BB%BF)
- [Rufus](https://rufus.ie/en_US/)
