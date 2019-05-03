
# play

`play`is the DSL key word that starts execution of all defined groups of targets/goals. We put this instruction at the end of every script, so it begin running the tests over the machines. Example:

* `play do ... end`

```ruby
play do
	...
end
```

* We write this instruction at the end of the rb script, to indicate that it's the moment to start the evaluation process.
* The `group/target` instructions defines the tests we want to do, but `play` instruction is used to start execution of all the groups/targets into every remote hosts of every case.
* If you don't write this instruccion, your tests will never be executed.
