# Creación de nuestro primer reto

¿Cómo crear nuestro propio reto en unos pocos pasos?

## PASO 1: Crear los ficheros base

Para crear un esquelo del nuevo proyecto:

```bash
cd PATH/TO/PROJECTS
teuton create foo
```

El último comando crea:
* `foo/start.rb`: Script
* `foo/config.yaml`: Fichero de configuración YAML
* `foo/.gitignore`: Para prevenir la subida de ficheros YAML al repositorio Git.

> También podemos crear manualmente estos ficheros.

---

## PASO 2: Personalizar los objetivos

Escribimos nuestros objetivos del reto, usando las palabras clave:
`target`, `goto` y `expect`. Veamos un ejemplo:

```ruby
group "Reto de prueba" do
	target "Existe el usuario <gandalf>"
	goto :host1, :exec => "id gandalf"
	expect result.count.equal(1)
end
```

El ejemplo anterior comprueba que exista el usuario *gandalf* en la máquina *host1*.

> Veamos lo que significan estas keywords:
> * `target "Existe el usuario <gandalf>"`, Define un texto que describe el objetivo que vamos a comprobar con nuestras propias palabras. De esta forma cuando leamos el informe nos será más sencillo interpretar los resultados.
> * `goto :host1, :exec => "id gandalf"`: Ejecuta el comando especificado
dentro de la máquina *host1*. Por defecto, la conexión con la máquina remota se hace usando SSH.
> * `expect result.count.equal(1)`: Después de ejecutar el comando necesitamos comprobar si contando el número de líneas del resultado obtenido coincide con el valor esperado. Esto es, 1.

---

## PASO 3: Personalizar el fichero de configuración

Como paso final, necesitamos un fichero de configuración en formato YAML
(`foo/config.yaml`) o JSON. Este fichero contiendrá los parámetros, y las configuraciones de los hosts, usados por nuestro reto.

> Veamos un ejemplo:
>
> ```yaml
> ---
> :global:
>   :host1_username: root
> :cases:
> - :tt_members: Student 01
>   	:host1_ip: 1.1.1.1
>   	:host1_password: clave-root-para-student-01
> - :tt_members: Student 02
>   	:host1_ip: 2.2.2.2
>   	:host1_password: clave-root-para-student-02
> ```

El fichero de configuración anterior configura 2 casos (concursantes)
con sus propios parámetros. El script usa esta información cuando ejecuta cada caso.

## Paso 4: Ejecutar el reto

Ya sólo queda ejecutar el reto:

```bash
$ teuton foo
```

_¡Eso es todo!_