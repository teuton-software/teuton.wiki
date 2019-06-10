
## Description

Connect to remote host and executes command. The commadn output is saved into result object.

## Use

```ruby
goto :host1, :exec => "id obiwan"
goto :host1, :execute => "id david"
```

> ADVISE: I know that programers dislike `goto` sentence, but this is diferent. Think of it as english speaker, not as developer.

* This example connect to remote host identified by `host1`. Then we execute the command into it and save the output commadn into result object.
* `host1` is a lbal that identifies specific machine. Host information (ip, username, password, protocol) cames from config file.

## Examples

Execute `id obiwan` comand into remote host `linux1`.
```Ruby
  goto :linux1, :exec => "id obiwan"
  goto :linux1, :execute => "id obiwan"
  goto :linux1, exec: "id obiwan"
  goto :linux1, execute: "id obiwan"
```

Execute `id david` command into `localhost`.

```Ruby
  goto :localhost, :exec => "id david"
  goto :localhost, :execute => "id david"
  run "id david"
```
