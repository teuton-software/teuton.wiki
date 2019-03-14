
# Modos de uso

Hay varios modos de usar **Teuton**: Aula, Concurso y Solitario.

Para cada modo habrá dos tipos de nodos: Nodo-T y Nodo-S.

## Modo aula (classroom)

En este modo usamos la herramienta **Teuton** para que un profesor pueda evaluar el trabajo realizado por sus alumnos en sus máquinas reales y/o virtuales. Además dichas máquinas pueden estar en remoto. Sólo se necesita poder acceder a ellas a través de la red.

En este caso tendremos:

| Nodo        | Descripción |
| ----------- | ----------- |
| T | El profesor instala Teutón en su equipo, y éste se conectará de forma remota (por SSH) a las máquinas de los alumnos. |
| S | Cada uno de los equipos de los alumnos. |

## Modo concurso (contest)

En esta modalidad tendremos concursantes que deciden hacer una serie de retos y ejecutan Teutón en sus máquinas para verificar que van cumpliendo los retos.

En cada ejecución Teutón envía los resultados al equipo central de los jueces.

| Nodo | Descripción                                                  |
| ---- | ------------------------------------------------------------ |
| T    | Cada concursante instala Teutón en su equipo y se conectará vía SSH al servidor de los jueces. |
| S    | El servidor que usan los jueces para acumular todos los resultados. |

## Modo reto solitario (standalone)

Lo instalamos en nuestra máquina y vamos haciendo los retos que queramos a nuestro ritmo. Es una forma de aprender en solitario.

| Nodo        | Descripción |
| ----------- | ----------- |
| T    | Instalamos Teutón en nuestra máquina de retos. |
| S    | No es necesario. |
