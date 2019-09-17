
## Description

`send` is used to copy Teuton reports into remote machines.

> On Teuton version 2.0.x, `send` only works when remote OS type is UNIX base, like GNU/Linux, MACOS, BSD, etc.


## Usage

```ruby
start do
    export
    send :copy_to => :host1
end
```

* `send` instruction must be execute after `export`. Reports must be generated before send them, of course.
* `host1`, it' the label that identified remote host. This information must be configured into config file.
* `send :copy_to => :host1`, copy every case resport file into temp directory on remote host `host1`.

## Other uses

| Action | Description |
| ------ | ----------- |
| `send :copy_to => :host1, :remote_dir => "/home/david"` | Reports will be saved into "/home/david" directory in remote machine `host1`. |
| `send :copy_to => :host1, :prefix => "2016_"` | Case report will be save into temp directory on every host `host1`, named as `2016_case-XX.txt`. |
