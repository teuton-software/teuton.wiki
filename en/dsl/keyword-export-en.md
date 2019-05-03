# export

```ruby
    start do
      export
    end
```

* `export`, same as `export :all`
* `export :all`, create output report file for every case, with their final results. By default, it is use TXT as output format.
* `export :format => :txt`, define TXT ouput format. Other output formats availables are: `:txt`, `:colored_text`, `:yaml`, `:json`.


## Ejemplos

Run challenge and build reports using default output format:
```
    start do
      export
    end
```

Run challenge and build reports using `colored_text` output format:
```
    start do
      export :format => :colored_text
    end
```
