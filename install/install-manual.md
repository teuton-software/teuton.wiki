
# Manual installation

Para usar *Teuton* hay distintos [modos](./modos.md).
Pero cada modo hay dos tipos de nodos o instalaciones. Estas son:

* **Instalación de Nodo-T o nodo teutón**: Es un host que tiene instalado el software Teutón.
* **Instalación de Nodo-S o nodo SSH**: Es un host que tiene instalado el servidor SSH.

---

## NODO-T: Instalación manual

| Id | Paso             | Descripción |
| -- | ---------------- | ----------- |
| 1  | Instalar Git     |  |
| 2  | Instalar Ruby    | Se requiere porque el programa está desarrollado en ruby. Ejecutar `ruby -v` (2.1.3p242+) para comprobar la versión actual de ruby. |
| 3  | Instalar Rake | Usar comando `gem install rake`. Luego para comprobar la versión hacer `rake --version` (10.4.2+). |
| 4  | Descargar el proyecto | (a) `git clone https://github.com/dvarrui/teuton.git` (b) Descargando y descomprimiendo el [zip](https://github.com/dvarrui/teuton-panel/archive/master.zip). |
| 5  | Instalar las gemas | `cd teuton` para entrar en la carpeta del proyecto, y ejecutar `rake gems` para instalar las bibliotecas (gemas) necesarias en nuestro sistema. |
| 7  | Comprobación final | `rake` |

---

# NODO-S: Manual installation

* Install SSH server on your host.

> How to [install SSH on Windows](windows-ssh)
