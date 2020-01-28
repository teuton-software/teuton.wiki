
There are different Teuton [Modes of use](#Modes of use). For every mode there are 2 node types and every node has their own installation script:

- **T-node**: This host has installed Teuton software.
- **S-node**: This host has installed SSH server.

> Consult [[Installation scripts test results]] to ensure if your favorite OS script installation has been tested.

# T-NODE installation

## GNU/Linux installation

Run this command as `root` user:

```bash
wget -qO- https://raw.githubusercontent.com/teuton-software/teuton/master/bin/linux_t-node_install.sh | bash
```

## Mac OS X installation

Run this command as admin user (member of `admin` group):

```bash
curl -sL https://raw.githubusercontent.com/teuton-software/teuton/master/bin/macosx_t-node_install.sh | bash
```

> No `root` user.

## Windows installation

Requirements:
- Windows 7+ / Windows Server 2003+
- PowerShell v2+

Run this command on **PowerShell (PS)** as `Administrator` user:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/teuton-software/teuton/master/bin/windows_t-node_install.ps1'))
```

# S-NODE installation

This is, SSH server installation.

> The user from T-NODE have to know admin password/user to establish SSH connections to S-NODE.

## GNU/Linux installation

Run this command as `root` user:

```bash
wget -qO- https://raw.githubusercontent.com/teuton-software/teuton/master/bin/linux_s-node_install.sh | bash
```

## Mac OS X installation

Run this command as `root` user:

```bash
curl -sL https://raw.githubusercontent.com/teuton-software/teuton/master/bin/macosx_s-node_install.sh | bash
```

## Windows installation

Requirements:
* Windows 7+ / Windows Server 2003+
* PowerShell v2+

Run this command on **PowerShell (PS)** as `Administrator` user:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/teuton-software/teuton/master/bin/windows_s-node_install.ps1'))
```
