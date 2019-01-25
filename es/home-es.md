# Teuton

```
TEUTON son unidades de pruebas para máquinas.
TEUTON comprueba toneladas de objetivos en toneladas de máquinas.
```

Es una herramienta que permite ejecutar una serie de unidades de prueba en una o más máquinas remotas, o en local. Estas unidades de prueba están orientadas a comprobar si la configuración del sistema cumple unos requisitos determinados.

Ofrece un [*DSL*](keywords-es) (lenguaje específico de dominio) que facilita la definición de los retos (challenges). Los retos a su vez están compuestos por objetivos (targets), que son verificados mediante unidades de prueba (tests).

## Descripción

Teuton funciona en diferentes [modos](modes-es).

El modo más frecuente es el modo aula, que funciona de la siguiente forma:

1. **El EVALUADOR define un reto o actividad práctica** para un grupo de máquinas que consiste en una lista de objetivos a cumplir, y cómo comprobar que dichos objetivos se han cumplido.
1. **Cada CONCURSANTE realiza el trabajo para cumplir los objetivos del reto** en su propia máquina virtual y/o real.
1. **El EVALUADOR ejecuta la herramienta**, que automáticamente
evalúa los trabajos y crea informes individuales por máquina y un resumen global.

> **NOTA**
> * Las máquinas evaluadas deben estar accesibles de forma remota por la máquina del evaluador.
> * Actualmente se pueden usar los protocolos de acceso remoto
SSH y Telnet.
> * Además el evaluador debe disponer de credenciales con privilegios administrativos para conectar en las máquinas remotas.

---

## Demostración rápida

Cada reto consiste de 2 ficheros, como podemos ver en el siguiente ejemplo:

| Fichero | Descripción |
| ------- | ----------- |
| [example-01.rb](https://raw.githubusercontent.com/dvarrui/teuton-challenges/master/docs/examples/example-01.rb) | Script que define el reto |
| [example-01.yaml](https://raw.githubusercontent.com/dvarrui/teuton-challenges/master/docs/examples/example-01.yaml) | Fichero que contiene las configuraciones para cada máquina evaluada (casos) |

Para ejecutar el reto de ejemplo con [Teuton](command-es) haremos:

`teuton example-01.rb`

> **Resultados**
>
> * Veremos un breve *informe en la pantalla*.
> * los *ficheros de salida* en su versión extendida se guardan en el directorio `./var/example-01/out/`.
> * Existen más actividades en el repositorio de GitHub [`dvarrui/teuton-challenges`](https://github.com/dvarrui/teuton-challenges). Este es un buen sitio donde guardar los scripts que vayamos creando para definir nuestras actividades. Periódicamente irán apareciendo nuevos retos.

---

**Teuton** está bien, pero se puede mejorar (como todo en la vida). Nos gustaría que otros usuarios (interesados en sistemas, unidades de prueba y/o en educación) la conozcan, y recibir comentarios, sugerencias o colaboraciones para mejorar la herramientas.

¡Muchas gracias!
