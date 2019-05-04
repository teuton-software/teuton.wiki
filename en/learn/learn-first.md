# Creating our first activity

How to create our own challenge, in few steps:

---

## STEP 1: Create skeleton

Create skeleton for a new project: `teuton create foo`

**Example**:
```bash
$ teuton create foo

[INFO] Create project <foo>
* Create dir        => foo
* Create dir        => foo/assets
* Create file       => foo/start.rb
* Create file       => foo/config.yaml
* Create file       => foo/.gitignore
* Create file       => foo/assets/README.md
```

> You can also create these files by hand.

This command will create:

| File/Directory  | Description    |
| --------------- | -------------- |
| foo             | Base directory |
| foo/assets      | Base directory for assest (images and text files) |
| foo/start.rb    | Main Script    |
| foo/config.yaml | YAML configuration file |
| foo/.gitignore  | Prevent uploading YAML files to git repository |
| foo/assets/README.md | Statement of practice |

---

## STEP 2: Personalize your targets

Write your own targets using the keywords: `target`, `goto` and `expect`. Let's see an example:

```ruby
group "Demo" do

	target "Checking user yoda"
	goto   :host1, :exec => "id yoda"
	expect result.grep("yoda").count.equal(1)

end
```

The above example checks if 'yoda' user exists, on *host1* system.

> Let's see the keywords used:
>
> * `target "Checking user <yoda>"`, Describe the target with our words, so every one could easily understand what we are trying
to check.
> * `goto :host1, :exec => "id yoda"`: Execute the command
into the target host.
> * `expect result.grep("yoda").count.equal(1)`: Compare obtained result with our expectations.

---

## STEP 3: Personalize Configfile

We need a YAML configuration file (`foo/config.yaml`) or JSON. This file contains host and user params used by our challenge (script).

**Example**:

```yaml
---
:global:
 :host1_username: root
:cases:
- :tt_members: Student 01
 	:host1_ip: 1.1.1.1
 	:host1_password: root-password-student-01
- :tt_members: Student 02
 	:host1_ip: 2.2.2.2
 	:host1_password: root-password-student-02
```

The above file configures 2 diferents cases with their own params. The script use this information when execute every case.

---

## STEP 4: run the challenge

Now we only have to run the challenge:

```bash
$ teuton foo
```

_That's all!_
