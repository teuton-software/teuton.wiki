In this example, we'll see how to define targets. A target is a feature we want to measure or check on every host.

Every job will be performed by one or several students. And we'll call it cases. Every case has an argument that indicates their members.

## Requirements

* Script: [example-01.rb](https://raw.githubusercontent.com/teuton-software/teuton-challenges/master/docs/examples/example-01.rb)
* Config file: [example-01.yaml](https://raw.githubusercontent.com/teuton-software/teuton-challenges/master/docs/examples/example-01.yaml)
* Description: Check if user `root` exists on `localhost` machine.
* Requirements: Commands are executed on local operating system.
* Host operating system: GNU/Linux

## Script

We can see the next commands in the script:
* **target**: Description of the goal to be tested.
* **run**: Execute a command on localhost machine. Localhost's operating system has to be GNU/Linux because the command to be executed is `id root`, or any other compatible OS.
* **expect**: Evaluate if the result contains expected value.

## Config file

This example is not using config file.

## Execution

To run this example we do `teuton docs/examples/example-01.rb`, y
veremos la siguiente [salida por pantalla](https://raw.githubusercontent.com/wiki/teuton-software/teuton/examples/01/resume.txt):

On *HISTORY* seccion we see all our cases resumed. By now we only have one case (case_01) that has final result 100%. Thats mean that all targets from challenge example-01 has been completed.

## Results report

More detail information about every case (report files) are saved into `var/example-01` directory.

```
var/example-01/
├── case-01.txt
└── resume.txt
```

Out case has ID 01, so we'll review `var/example-01/case-01.txt` [file](https://raw.githubusercontent.com/wiki/teuton-software/teuton/examples/01/case-01.txt).

## Summary

Using `target`, `run` and `expect` keywords, as many times we want into the challenges, we could check more features.

The objectives always, must be into one `group "name" do ... end` block.

It's posible to write more `group` block as we need.

---

# Report information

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
