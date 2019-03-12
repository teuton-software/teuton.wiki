# Proceso de instalación y software necesario

Para usar *Teuton* hay distintos [modos](./modes-es). Para cada modo hay dos tipos de nodos o instalaciones:

* **Instalación de Nodo-T o nodo teutón**: Es un host que tiene instalado el software Teuton.
* **Instalación de Nodo-S o nodo SSH**: Es un host que tiene instalado el servidor SSH.

Es posible consultar los sistemas operativos donde se han probado los scripts de instalación en el siguiente [enlace](installation-tests-es).

## Instalación del NODO-T

### NODO-T: Instalación para GNU/Linux

Ejecutar el siguiente comando como `root`:

```bash
wget -qO- https://raw.githubusercontent.com/dvarrui/teuton/master/bin/linux_t-node_install.sh | bash
```

### NODO-T: Instalación para Mac OS X

Ejecutar el siguiente comando con un usuario administrador (perteneciente al grupo `admin`):

```bash
curl -sL https://raw.githubusercontent.com/dvarrui/teuton/master/bin/macosx_t-node_install.sh | bash
```

> No ejecutar como `root`.

### NODO-T: Instalación en Windows

Requerimientos:

* Windows 7+ / Windows Server 2003+
* PowerShell v2+

Ejecutar el siguiente comando como `Administrador` desde:

* Símbolo del sistema (CMD)

```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/dvarrui/teuton/master/bin/windows_t-node_install.ps1'))" && SET "PATH=%PATH%;%PROGRAMFILES%\teuton"
```

* PowerShell (PS)

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/dvarrui/teuton/master/bin/windows_t-node_install.ps1'))
```

### NODO-T: Instalación manual

| Id | Paso             | Descripción |
| -- | ---------------- | ----------- |
| 1  | Instalar Git     |  |
| 2  | Instalar Ruby    | Se requiere porque el programa está desarrollado en ruby. Ejecutar `ruby -v` (2.1.3p242+) para comprobar la versión actual de ruby. |
| 3  | Instalar Rake | Usar comando `gem install rake`. Luego para comprobar la versión hacer `rake --version` (10.4.2+). |
| 4  | Descargar el proyecto | (a) `git clone https://github.com/dvarrui/teuton.git` (b) Descargando y descomprimiendo el [zip](https://github.com/dvarrui/teuton-panel/archive/master.zip). |
| 5  | Instalar las gemas | `cd teuton` para entrar en la carpeta del proyecto, y ejecutar `rake gems` para instalar las bibliotecas (gemas) necesarias en nuestro sistema. |
| 7  | Comprobación final | `rake` |

## Instalación del NODO-S

Esto es, cómo instalar el servidor SSH.

> El usuario del NODO-T debe conocer usuario/clave del NODO-S.

### NODO-S: Instalación para GNU/Linux

Ejecutar el siguiente comando como `root`:

```bash
wget -qO- https://raw.githubusercontent.com/dvarrui/teuton/master/bin/linux_s-node_install.sh | bash
```

### NODO-S: Instalación para Mac OS X

Ejecutar el siguiente comando como `root`:

```bash
curl -sL https://raw.githubusercontent.com/dvarrui/teuton/master/bin/macosx_s-node_install.sh | bash
```

### NODO-S: Instalación en Windows

Requerimientos:

- Windows 7+ / Windows Server 2003+
- PowerShell v2+

Ejecutar el siguiente comando como `Administrador` desde:

* Símbolo del sistema (CMD)

```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/dvarrui/teuton/master/bin/windows_s-node_install.ps1'))"
```

* PowerShell (PS)

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/dvarrui/teuton/master/bin/windows_s-node_install.ps1'))
```

