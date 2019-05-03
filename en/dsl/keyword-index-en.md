# DSL keywords

To define and run our activity test we use the next DSL key words:

## Define instructions

These are the main DSL key words, usefull to define items to be evaluated.

| DSL                  | Description |
| :------------------- | :---------- |
| [group](./keyword-group-en.md) | Define a group of items to check. |
| [target](./keyword-target-en.md)| Define a target. This is the item to be checked. |
| [goto](./keyword-goto-en.md)    | Execute command into remote host. |
| [run](./keyword-run-en.md)      | Execute command into localhost. |
| [result](./keyword-result-en.md)| Contain the output of previous `goto` order. |
| [expect](./keyword-expect-en.md)| Check the obtained result with the expected value. |

## Execution instructions

`play`is the DSL key word that starts execution of all defined tasks.
We put this instruction at the end of every script, so it begin
running the tests over the machines. Example:

* `play do ... end`

```
    play do
      ...
    end
```

* We write this instruction at the end of the rb script, to indicate that it's the moemnt to start the evaluation process.
* The `group` instructions define the test we want to do, but `play` instruction is used to start execution of all the tasks/targets into every remote hosts of every case.
* If you don't write this instruccion, your tests will never be executed.

## Report instructions

Other DSL key word related with reports and information.

| DSL                  | Descripción |
| :------------------- | :---------- |
| [show](./show.md)    | Show the results on screen. |
| [export](./export.md)| Make reports with the results of every evaluation. |
| [send](./send.md)    | Send copy of report file to remote host. |
