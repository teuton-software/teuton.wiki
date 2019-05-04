
## Description

Teuton has several ways of use or [modes](modes-en).

For example, classroom mode work like this:

1. **The TEACHER defines a challenges o Test Units** for a group of machines. This consist on a list of targets/goals to be achieved, and how to verify these targets/goals.
1. **Every STUDENT does their job to satisfied challenges targets/goals** into their own virtual or real machine.
1. **The TEACHEREl EVALUADOR run this tool**, and the software automatically evaluates every machine, generates output reports for every student, and generates final resume report.

> **NOTE**
> * All hosts must be accesible remotely from teacher's host.
> * By now, we can use SSH and Telnet protocol.
> * The teacher must have privilegied user/password on every remote machine.

---

# Quick demo

Every TEUTON challenge/activity consists of 2 files. Let's look at this demo:

| File                          | Description |
| ----------------------------- | ----------- |
| examples/example-01.rb   | Defines TEUTON activity (DSL) |
| examples/example-01.yaml | Configuration file with every student machine |

Run this demo with [Teuton](./docs/en/command.md) with:
`ruby teuton examples/example-01.rb`

> **Results**
>
> * You will see a brief *report on the screen* during execution.
> * The extended *output files* are saved into `./var/example-01/out/` directory.
> * There exists more activities into the `dvarrui/teuton-challenges` GitHub repository. This is a good place where save your own TEUTON challenges.
