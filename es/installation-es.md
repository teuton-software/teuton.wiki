# Proceso de instalación y software necesario

Para usar *Teuton* hay distintos [modos](./modes-es).
Pero cada modo hay dos tipos de nodos o instalaciones. Estas son:

* **Instalación de Nodo-T o nodo teutón**: Es un host que tiene instalado el software Teutón.
* **Instalación de Nodo-S o nodo SSH**: Es un host que tiene instalado el servidor SSH.

---

# Instalación del NODO-T

## NODO-T: Instalación para OpenSUSE

Descargar [fichero](https://raw.githubusercontent.com/dvarrui/teuton/master/bin/opensuse_t-node_install.sh) y ejecutarlo:

`curl https://raw.githubusercontent.com/dvarrui/teuton/master/bin/opensuse_t-node_install.sh | sh`

## NODO-T: Instalación para Debian

Descargar [fichero](https://raw.githubusercontent.com/dvarrui/teuton/master/bin/debian_t-node_install.sh) y ejecutarlo:

`curl https://raw.githubusercontent.com/dvarrui/teuton/master/bin/debian_t-node_install.sh | sh`

## NODO-T: Instalación en Windows

* Descargar [fichero](https://raw.githubusercontent.com/dvarrui/teuton/master/bin/windows_t-node_install.bat) y ejecutarlo:

`curl https://raw.githubusercontent.com/dvarrui/teuton/master/bin/windows_t-node_install.bat > windows_t-node_install.bat`

## NODO-T: Instalación manual

| Id | Paso             | Descripción |
| -- | ---------------- | ----------- |
| 1  | Instalar git     |  |
| 2  | Instalar ruby    | Se requiere porque el programa está desarrollado en ruby. Ejecutar `ruby -v` (2.1.3p242) para comprobar la versión actual de ruby. |
| 3  | Instalar rake | Usar comando `gem install rake`. Luego para comprobar la versión hacer `rake --version` (>= 10.4.2) |
| 4  | Descargar el proyecto | (a) `git clone https://github.com/dvarrui/teuton.git` (b) Descargando el zip desde la página del repositorio GitHub |
| 5  | Instalar las gemas | `cd teuton`, entrar en la carpeta del proyecto, y ejecutar `rake gems` para instalar las bibliotecas (gemas) necesarias en nuestro sistema |
| 6  | Descargar los retos de ejemplo | `rake get_challenges` |
| 7  | Comprobación final | `rake` |

---

# Instalación del NODO-S

Esto es, cómo instalar el servidor SSH.

> El usuario del NODO-T debe conocer usuario/clave del NODO-S.

## NODO-S: Instalación para OpenSUSE

Descargar [fichero](https://raw.githubusercontent.com/dvarrui/teuton/master/bin/opensuse_s-node_install.sh) y ejecutarlo:

`curl https://raw.githubusercontent.com/dvarrui/teuton/master/bin/opensuse_s-node_install.sh | sh`

## NODO-S: Instalación para Debian

Descargar [fichero](https://raw.githubusercontent.com/dvarrui/teuton/master/bin/debian_s-node_install.sh) y ejecutarlo:

`curl https://raw.githubusercontent.com/dvarrui/teuton/master/bin/debian_s-node_install.sh | sh`

## NODO-S: Configuración en Windows

* [Instalar Servidor SSH en Windows](windows-ssh-installation-es)
* [Instalar Servidor Telnet en Windows](windows-telnet-installation-es) NO recomendado.
