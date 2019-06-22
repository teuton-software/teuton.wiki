
## Description

`target` instruction is used to begin new target/goal definition, and sets its description.

## Use

```ruby
target "Write here your description"
```

* Define target description. Use your own words to describe it, so everybody could understand what is going to be measured.
* This text will be shown into reports to help us understand output information easily.

## Alias

It's the same as

```ruby
target "Write here your description", :weight => 1.0
```

or

```ruby
goal "Write here your description"
```

## Weight

By default weight is 1.0, but it's posible specified other value:

```ruby
target "Write here your description", :weight => 2.5
```
