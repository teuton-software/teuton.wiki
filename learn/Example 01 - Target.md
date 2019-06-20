
_Learn how to create our first target._

A target is a feature you want to measure or check.

> This example is on GitHub repository `teuton-challenge` at `learn/learn-01-target/`.

Let's see an example:

```ruby
group "learn-01-target" do
  
  target "Exist <david> user"
  run "id david"
  expect "david"

end

play do
  show
  export
end
```

This file has two sections: group and play

## Group section (Definitions)

It's where we define targets using these words:
* **target**: Description of the goal to be tested.
* **run**: Execute a command `id david` on localhost machine. * **expect**: Evaluate if the result contains expected value.

> Localhost's OS must be GNU/Linux (any other compatible OS) because the command used is `id david`.

## Play section (Execution)

Runing this example:

```bash
 $ teuton learn/learn-01-target
[INFO] ScriptPath => /home/david/proy/repos/teuton.d/challenges/learn/learn-01-target/start.rb
[INFO] ConfigPath => /home/david/proy/repos/teuton.d/challenges/learn/learn-01-target/config.yaml
[INFO] TestName   => learn-01-target
==================================
Executing [teuton] (version 2.0.0)
[INFO] Running in parallel (2019-06-20 01:37:57 +0100)
.
[INFO] Duration = 0.013580866 (2019-06-20 01:37:58 +0100)


==================================
INITIAL CONFIGURATIONS
+---------------+------------------------------------------------------------------------------+
| tt_title      | Executing [teuton] (version 2.0.0)                                           |
| tt_scriptname | /home/david/proy/repos/teuton.d/challenges/learn/learn-01-target/start.rb    |
| tt_configfile | /home/david/proy/repos/teuton.d/challenges/learn/learn-01-target/config.yaml |
| tt_testname   | learn-01-target                                                              |
| tt_sequence   | false                                                                        |
+---------------+------------------------------------------------------------------------------+
CASE RESULTS
+---------+-------------+-----------+
| Case ID | % Completed | Members   |
| Case_01 | 100%        | anonymous |
+---------+-------------+-----------+
FINAL VALUES
+-------------+---------------------------+
| start_time  | 2019-06-20 01:37:57 +0100 |
| finish_time | 2019-06-20 01:37:58 +0100 |
| duration    | 0.013580866               |
+-------------+---------------------------+

[1:37:58] ~/proy/repos/teuton.d/challenges master✔
 $


```
 y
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
