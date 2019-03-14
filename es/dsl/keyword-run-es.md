# run

```ruby
run "id david"
```

* Con esta instrucción ejecutamos el comandos en la máquina local. Esto es, donde se está ejecutando el programa `Teuton`.

## Alias

```ruby
goto :localhost, :execute => "id david"
```

## Ejemplos

Ejecuta el comando `id obiwan` en la máquina local:
* `run "id obiwan"`

Ejecuta el comando `id david` en la máquina `localhost`.
* `run "id david"`
