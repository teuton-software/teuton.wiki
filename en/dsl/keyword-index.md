# DSL key words

To define and run our activity test we use the next DSL key words:

## Define instructions

These are the main DSL key words, usefull to define items to be evaluated.

| DSL                           | Description |
| :---------------------------- | :---------- |
| [group](./keyword-group.md)   | Define a group of items to check. |
| [target](./keyword-target.md) | Define a target. This is the item to be checked. |
| [goto](./keyword-goto.md)     | Execute command into remote host. |
| [run](./keyword-run.md)       | Execute command into localhost. |
| [result](./keyword-result.md) | Contain the output of previous `goto` order. |
| [expect](./keyword-expect.md) | Check the obtained result with the expected value. |

---

## Execution instructions


DSL key word related with reports and information.

| DSL                          | Descripción |
| :--------------------------- | :---------- |
| [play](./keyword-play.md)       | Run the challenge. |
| [show](./keyword-show.md)    | Show the results on screen. |
| [export](./keyword-export.md)| Make reports with the results of every evaluation. |
| [send](./keyword-send.md)    | Send copy of report file to remote host. |
