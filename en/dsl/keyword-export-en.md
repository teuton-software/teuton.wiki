# export

```ruby
    play do
      export
    end
```

* `export`, it is the same as `export :all`
* `export :all`, create output report file for every case, with their final results. By default, it is use TXT as output format.
* `export :format => :txt`, define TXT ouput format. Other output formats availables are: `:txt`, `:colored_text`, `:yaml` and `:json`.


## Examples

Run challenge and build reports using default output format:
```
    play do
      export
    end
```

Run challenge and build reports using `colored_text` output format:
```
    play do
      export :format => :colored_text
    end
```
