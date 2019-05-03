# run

```ruby
    run "id david"
```

* This instruction execute commands on local machine and save results into `result` object.
* Local machine is where the `Teuton` program is running.

**Example**: `run "id david"`, execute the command `id david` on the localhost:

**Alias**: In fact it's the same as doing `goto :localhost, :execute => "id david"`.

> Then, why have another instruction? Because there are people who like doing this way.
