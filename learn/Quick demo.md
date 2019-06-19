
Every TEUTON challenge (Test Unit) consists of 2 files:
* Test file: RB file with test (target/goal) definitions.
* Config file: YAML or JSON file with params configuration.

Let's look at demo `example-01`:

| File                              | Description                   |
| --------------------------------- | ----------------------------- |
| learn/learn-03-config/start.rb    | Defines TEUTON activity (DSL) |
| learn/learn-03-config/config.yaml | Configuration file with every student machine |

## Running

Run this demo with `teuton` command:
`teuton learn/learn-03-config`

```
$ teuton learn/example-03
[INFO] ScriptPath => .../learn/example-01/start.rb
[INFO] ConfigPath => .../learn/example-01/config.yaml
[INFO] TestName   => example-01
==================================
Executing [teuton] (version 2.0.0)
[INFO] Running in parallel (2019-06-12 08:27:54 +0100)
..
[INFO] Duration = 0.021560305 (2019-06-12 08:27:54 +0100)


==================================
INITIAL CONFIGURATIONS
+---------------+----------------------------------------+
| tt_title      | Executing [teuton] (version 2.0.0)     |
| tt_scriptname | .../learn/example-01/start.rb          |
| tt_configfile | .../learn/example-01/config.yaml       |
| tt_testname   | example-01                             |
| tt_sequence   | false                                  |
+---------------+----------------------------------------+
CASE RESULTS
+---------+-------------+-----------+
| Case ID | % Completed | Members   |
| Case_01 | 100%        | anonymous |
+---------+-------------+-----------+
FINAL VALUES
+-------------+---------------------------+
| start_time  | 2019-06-12 08:27:54 +0100 |
| finish_time | 2019-06-12 08:27:54 +0100 |
| duration    | 0.021560305               |
+-------------+---------------------------+
```

During execution, you will see a brief output on screen.

## Reports

Detail *output reports* are saved into `var/learn-03-config/` directory.

Directory tree:
```
var
└── learn-03-config
    ├── case-01.txt
    └── resume.txt
```

Resume report:
```
$ more var/example-01/resume.txt
CONFIGURATIONS
+---------------+------------------------------------+
| tt_title      | Executing [teuton] (version 2.0.0) |
| tt_scriptname | .../learn/example-01/start.rb      |
| tt_configfile | .../learn/example-01/config.yaml   |
| tt_testname   | example-01                         |
| tt_sequence   |                                    |
+---------------+------------------------------------+

TEST
+---------+-------------+-----------+
| Case ID | % Completed | Members   |
| Case_01 | 100%        | anonymous |
+---------+-------------+-----------+

RESULTS
+-------------+---------------------------+
| start_time  | 2019-06-12 08:27:54 +0100 |
| finish_time | 2019-06-12 08:27:54 +0100 |
| duration    | 0.021560305               |
+-------------+---------------------------+
```

Case 01 report:
```
$ more var/example-01/case-01.txt
CONFIGURATIONS
+------------+-----------+
| tt_members | anonymous |
| tt_skip    | false     |
+------------+-----------+

TEST
=================

GROUP: example 01

 01 (1.0/1.0)
     Description : Exist user <root>
     Command     : id root
     Duration    : 0.005 (local)
     Alterations : find(root) & count
     Expected    : Greater than 0 (String)
     Result      : 1 (Integer)
 02 (1.0/1.0)
     Description : Check root shell
     Command     : cat /etc/passwd
     Duration    : 0.003 (local)
     Alterations : find(root) & find(/bin/bash) & count
     Expected    : Greater than 0 (String)
     Result      : 1 (Integer)

RESULTS
+--------------+---------------------------+
| case_id      | 1                         |
| start_time_  | 2019-06-12 08:27:54 +0100 |
| finish_time  | 2019-06-12 08:27:54 +0100 |
| duration     | 0.008516062               |
| unique_fault | 0                         |
| max_weight   | 2.0                       |
| good_weight  | 2.0                       |
| fail_weight  | 0.0                       |
| fail_counter | 0                         |
| grade        | 100                       |
+--------------+---------------------------+
```
