# DSL key words

To define and run our activity test we use the next DSL key words:

## Define instructions

These are the main DSL key words, usefull to define items to be evaluated.

| DSL                      | Description |
| :----------------------- | :---------- |
| [group](keyword-group)   | Define a group of items to check. |
| [target](keyword-target) | Define a target. This is the item to be checked. |
| [goto](keyword-goto)     | Execute command into remote host. |
| [run](keyword-run)       | Execute command into localhost. |
| [result](keyword-result) | Contain the output of previous `goto` order. |
| [expect](keyword-expect) | Check the obtained result with the expected value. |

---

## Execution instructions


DSL key word related with reports and information.

| DSL                     | Descripción |
| :---------------------- | :---------- |
| [play](keyword-play)    | Run the challenge. |
| [show](keyword-show)    | Show the results on screen. |
| [export](keyword-export)| Make reports with the results of every evaluation. |
| [send](keyword-send)    | Send copy of report file to remote host. |
