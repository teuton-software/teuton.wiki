In this example, we'll see how to define evaluable targets. A target is a feature we want to measure or check on every host. Every job will be performed by one or several students. And we'll call it cases. Every case has an argument that indicates their members.

## Requirements

* Script: [example-01.rb](https://raw.githubusercontent.com/teuton-software/teuton-challenges/master/docs/examples/example-01.rb)
* Config file: [example-01.yaml](https://raw.githubusercontent.com/teuton-software/teuton-challenges/master/docs/examples/example-01.yaml)
* Description: Check if user `obiwan` exists on `localhost` machine.
* Requirements: Commands are executed on local operating system.
* Host operating system: GNU/Linux

## Script

We can see the next commands in the script:
* **target**: Description of the test is going to be performed.
* **goto**: Execute a command on localhost machine. Localhost's operating system has to be GNU/Linux because the command to be executed is `id obiwan | wc -l`, or any other compatible OS.
* **expect**: Evaluate if the result is the expected.

## Config file

El fichero de configuración no establece ninguna variable global, y sólo contiene un caso. Este caso tiene los siguientes parámetros:

* **tt_members**: Names of the members of the group in comma separated list format.

## Execute the script

Para ejecutar el script hacemos `./teuton challenges/docs/examples/example-01.rb`, y
veremos la siguiente [salida por pantalla](https://raw.githubusercontent.com/wiki/teuton-software/teuton/examples/01/resume.txt):

En la sección *TARGETS HISTORY* vemos el resumen de todos los casos analizados
con su evaluación final. En este ejemplo, sólo tenemos un caso (case_01) que
tiene como resultado final un 0%. Esto quiere decir que no se ha completado ninguno
de los objetivos previstos para dicho caso.

> Cuando el valor final de la evaluación de cada caso es menor a 50% se aparecerá
el símbolo '?'.

## Results report

Para tener información más detalla y averiguar lo que ha pasado en cada caso, debemos
consultar el informe del mismo. Los informes se graban en `var/example-01/out`.

```
var/example-01/out/
├── case-01.txt
└── resume.txt
```

Puesto que nuestro caso es el 01, consultaremo el fichero `var/example-01/out/case-01.txt`.
[Ver ejemplo](https://raw.githubusercontent.com/wiki/teuton-software/teuton/examples/01/case-01.txt).

Como vemos en *TARGETS HISTORY* (que es donde se registran las acciones sobre los objetivos),
hay una acción puntuada con 0 puntos, en la que se esperaba como resultado un 1 y
se obtuvo un 0. El comando ejecutado fue `id obiwan|wc -l`. Por tanto, deducimos
que no se cumplió el objetivo de tener creado dicho usuario en el sistema.

En la zona *FINAL VALUES* del informe podemos ver los siguientes datos:
* El número de identificación del caso. Por si fueran más de uno facilitar su identificación.
En nuestro caso es `1`.
* Fecha/hora de inicio y finalización de la prueba de evaluación. Estos valores establecen
el periodo de tiempo en el que se realiza la prueba, y por tanto el periodo de tiempo en el
que se realiza la medición del cumplimiento de los objetivos. Es posible que el alumno
modifique el estado de la máquina fuera de dicho intervalo temporal, en cuyo caso, dichas
no modificaciones no serán tenidas en cuenta.
* Duración de la prueba de evaluación para ese caso concreto.
* `unique_fault`: En esta prueba no se usa. Lo veremos más adelante.
* Cada objetivo tiene un peso en la fórmulara de evaluación. Realmente para calcular
la nota final se usa una media ponderada de todos los objetivos. Por defecto
todos tienen pero 1, a menos que indiquemos otro valor diferente (ya veremos un ejemplo).
* `fail_counter`: Es la cantidad de objetivos fallados.
* `grade`: Es la puntuación final en %. En este caso 0 %.

## Summary

Podemos crear tantos objetivos evaluables como queramos, usando las instrucciones
`target`, `goto` y `expect`. Cuantas más pongamos, más exhaustiva será nuestra
evaluación.

Los objetivos deben ir siempre dentro de un bloque de tarea: `task "Task name" do ... end`.

Si tenemos muchos objetivos podemos agruparlos en varias tareas `task`.
Podemos tener tantas tareas y objetivos como necesitemos.