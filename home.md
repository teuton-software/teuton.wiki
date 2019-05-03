
![logo](images/logo.png)

# Teuton

```
TEUTON are test units for machines (everything).
TEUTON tests tons of goals on tons of machines.
```

Execute several Test Units into several remote hosts or into localhost.
This Test Units check if these hosts satisfied specified requirements.

We use [DSL](keyword-en) (Domain Specific Language) to define our challenges (Test Units). This challenges are formed by groups of targets (goalst). These targets/goal are verified by this tool.

---

## Description

Teuton has several ways of use or [modes](modes-en).

For example, classroom mode work like this:

1. **The TEACHER defines a challenges o Test Units** for a group of machines. This consist on a list of targets/goals to be achieved, and how to verify these targets/goals.
1. **Every STUDENT does their job to satisfied challenges targets/goals** into their own virtual or real machine.
1. **The TEACHEREl EVALUADOR run this tool**, and the software automatically evaluates every machine, generates output reports for every student, and generates final resume report.

> **NOTE**
> * All hosts must be accesible remotely from teacher's host.
> * By now, we can use SSH and Telnet protocol.
> * The teacher must have privilegied user/password on every remote machine.


# Introduction

*Classroom mode*

This is an Free Software tool, we use with computers in classroom (STEM laboratory). This tool helps teachers to evaluate remotely and automaticaly
the workclass done by the students into their machines.

*Conquest mode*

Also is usefull for sysadmins conquest or compettions. Where every
participant complete goals and targets on their own real/virtual
machiones. At the end the judges only have to run TEUTON and inmediately
(Well, perhaps after a few seconds) will get the results of every one.

*Challenge mode*

So you can do a local installation and use TEUTON to complete challenges on our local machine.

I'm using this application with my students. It's OK, but it could be improved (as everythieng of course). I would like other users (interested in sysadmin and teaching) to know it, and receive comments, suggestions or
collaborations to improve it.

Thanks!

---

# Quick demo

Every TEUTON challenge/activity consists of 2 files. Let's look at this demo:

| File                          | Description |
| ----------------------------- | ----------- |
| examples/example-01.rb   | Defines TEUTON activity (DSL) |
| examples/example-01.yaml | Configuration file with every student machine |

Run this demo with [Teuton](./docs/en/command.md) with:
`ruby teuton examples/example-01.rb`

> **Results**
>
> * You will see a brief *report on the screen* during execution.
> * The extended *output files* are saved into `./var/example-01/out/` directory.
> * There exists more activities into the `dvarrui/teuton-challenges` GitHub repository. This is a good place where save your own TEUTON challenges.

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
