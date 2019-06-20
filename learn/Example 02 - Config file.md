
_Learn how to use config file into your tests._

Tests can use params defined into config files. It's good idea save variable data separated into external config file.

> This example is on GitHub repository `teuton-challenge` at `learn/learn-02-config`.

Let's see an example (`start.rb`):

```ruby
group "learn 02 config" do

  target "Checking user <#{get(:username)}>"
  run "id #{get(:username)}"
  expect get(:username)

end

play do
  show
  # export using other output formats
  export :format => :colored_text
end

```

Config file (`config.yaml`):

```yaml
---
:global:
:cases:
- :tt_members: Student-name-1
  :username: david
- :tt_members: Student-name-2
  :username: fran
```

## Group section (Definitions)

In this section we define targets using keywords: target, run, expect and get.

* **get** keyword is used to read param from configuracion file. It's posible personalize tests separated for every case.

> Localhost's OS must be GNU/Linux (any other compatible OS) because the command used is `id david`.

## Play section (Execution)

Runing this example:

```bash
 $ teuton learn/learn-02-config
[INFO] ScriptPath => learn/learn-02-config/start.rb
[INFO] ConfigPath => learn/learn-02-config/config.yaml
[INFO] TestName   => learn-02-config
==================================
Executing [teuton] (version 2.0.1)
[INFO] Running in parallel (2019-06-20 11:20:49 +0100)
.id: «darth-maul»: no existe ese usuario
F
[INFO] Duration = 0.008375141 (2019-06-20 11:20:49 +0100)


==================================
INITIAL CONFIGURATIONS
+---------------+------------------------------------------------------------------------------+
| tt_title      | Executing [teuton] (version 2.0.1)                                           |
| tt_scriptname | /home/david/proy/repos/teuton.d/challenges/learn/learn-02-config/start.rb    |
| tt_configfile | /home/david/proy/repos/teuton.d/challenges/learn/learn-02-config/config.yaml |
| tt_testname   | learn-02-config                                                              |
| tt_sequence   | false                                                                        |
+---------------+------------------------------------------------------------------------------+
CASE RESULTS
+---------+-------------+----------------+
| Case ID | % Completed | Members        |
| Case_01 | 100%        | Student-name-1 |
| Case_02 |   0% ?      | Student-name-2 |
+---------+-------------+----------------+
FINAL VALUES
+-------------+---------------------------+
| start_time  | 2019-06-20 11:20:49 +0100 |
| finish_time | 2019-06-20 11:20:49 +0100 |
| duration    | 0.008375141               |
+-------------+---------------------------+
HALL OF FAME
+-----+---+
| 100 | * |
| 0   | * |
+-----+---+

```

---

## Informes de salida

Para tener más información sobre cada caso, y averiguar lo que ha pasado
con cada uno para obtener las puntuaciones finales, debemos consultar
los informes. Los informes se graban en `var/example-02/out`.

```
var/learn-02-config
├── case-01.txt
├── case-02.txt
└── resume.txt
```

### Informe de salida para `case-01`

Veamos el informe del caso 01, consultando el fichero `var/example-02/out/case-01.txt`.
[Consultar fichero](https://raw.githubusercontent.com/wiki/teuton-software/teuton/examples/02/case-01.txt).

### Informe de salida para `case-02`
Ahora vemos el informe del caso 02, consultando el fichero `var/example-02/out/case-02.txt`.
[Consultar fichero](https://raw.githubusercontent.com/wiki/teuton-software/teuton/examples/02/case-02.txt).

## Recordatorio

Dentro del fichero de configuración, podemos crear todas los parámetros/valor
que necesitamos para nuestro script/actividad.

Si las definimos en la zona `global` serán accesibles para todos los casos, y
si las definimos dentro de cada caso, sólo serán accesibles para dicho
caso particular.

Tener en cuenta que podemos usar los nombres que queramos para nuestras variables
de configuración, pero evitar que comiencen por `tt_`. Este prefijo está reservado
para variables de configuración específicas de la aplicación *SyadminGame*.

Algunos ejemplos son:
* `tt_members`: Que guarda una lista con los nombres de los miembros del grupo de trabajo.
* `tt_skip`: Toma los valores true/false. Y define si debemos procesar/evaluar este caso o no.
Por defecto, toma el valor `True`, y no es necesario especificarlo.
