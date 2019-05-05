
## Test a challenge without run it

```bash
$ teuton test docs/examples/example-01.rb
[INFO] ScriptPath => docs/examples/example-01.rb
[INFO] ConfigPath => docs/examples/example-01.yaml
[INFO] TestName   => example-01

+-----------------------------------------------+
| GROUPS: Create user obiwan using several ways |
+-----------------------------------------------+
(001) target Way 1: Checking user <obiwan> using commands
     goto   localhost and {:exec=>"id obiwan| wc -l"}
     expect 1 (String)
     weight 1.0

(002) target Way 2: Checking user <obiwan> using count! method
     goto   localhost and {:exec=>"id obiwan"}
     alter  count!
     expect 1 (String)
     weight 1.0

(003) target Way 3: Checking user <obiwan> using find! and count! methods with String arg
     goto   localhost and {:exec=>"cat /etc/passwd"}
     alter  find!(obiwan) & count!
     expect 1 (String)
     weight 1.0

(004) target Way 4: Checking user <obiwan, obi-wan> using find! and count! methods with Regexp arg
     goto   localhost and {:exec=>"cat /etc/passwd"}
     alter  find!((?-mix:obiwan|obi-wan)) & count!
     expect 1 (String)
     weight 1.0

+--------------+-------+
| DSL Stats    | Count |
+--------------+-------+
| Groups       | 1     |
| Targets      | 4     |
| Goto         | 4     |
|  * localhost | 4     |
| Uniques      | 0     |
| Logs         | 0     |
|              |       |
| Gets         | 0     |
| Sets         | 0     |
+--------------+-------+
+----------------------+
| Revising CONFIG file |
+----------------------+
```
