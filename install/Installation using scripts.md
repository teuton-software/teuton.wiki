Para usar *Teuton* hay distintos [Modes of use](Modes of use). Para cada modo hay dos tipos de nodos o instalaciones:

* **Instalación de Nodo-T o nodo teutón**: Es un host que tiene instalado el software Teuton.
* **Instalación de Nodo-S o nodo SSH**: Es un host que tiene instalado el servidor SSH.

Para consultar los sistemas operativos donde se han probado los scripts de instalación vaya al siguiente [Installation scripts test result](Installation scripts test result).

---

# Instalación del NODO-T

## NODO-T: Instalación para GNU/Linux

Ejecutar el siguiente comando como `root`:

```bash
wget -qO- https://raw.githubusercontent.com/teuton-software/teuton/master/bin/linux_t-node_install.sh | bash
```

## NODO-T: Instalación para Mac OS X

Ejecutar el siguiente comando con un usuario administrador (perteneciente al grupo `admin`):

```bash
curl -sL https://raw.githubusercontent.com/teuton-software/teuton/master/bin/macosx_t-node_install.sh | bash
```

> No ejecutar como `root`.

## NODO-T: Windows installation

Requerimientos:

* Windows 7+ / Windows Server 2003+
* PowerShell v2+

Ejecutar el siguiente comando como `Administrador` desde:

* Símbolo del sistema (CMD)

```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/teuton-software/teuton/master/bin/windows_t-node_install.ps1'))" && SET "PATH=%PATH%;%PROGRAMFILES%\teuton"
```

* PowerShell (PS)

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/teuton-software/teuton/master/bin/windows_t-node_install.ps1'))
```

---

# Instalación del NODO-S

Esto es, cómo instalar el servidor SSH.

> El usuario del NODO-T debe conocer usuario/clave del NODO-S.

## NODO-S: Instalación para GNU/Linux

Ejecutar el siguiente comando como `root`:

```bash
wget -qO- https://raw.githubusercontent.com/teuton-software/teuton/master/bin/linux_s-node_install.sh | bash
```

## NODO-S: Instalación para Mac OS X

Ejecutar el siguiente comando como `root`:

```bash
curl -sL https://raw.githubusercontent.com/teuton-software/teuton/master/bin/macosx_s-node_install.sh | bash
```

## NODO-S: Instalación en Windows

Requerimientos:

- Windows 7+ / Windows Server 2003+
- PowerShell v2+

Ejecutar el siguiente comando como `Administrador` desde:

* Símbolo del sistema (CMD)

```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/teuton-software/teuton/master/bin/windows_s-node_install.ps1'))"
```

* PowerShell (PS)

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/teuton-software/teuton/master/bin/windows_s-node_install.ps1'))
```
