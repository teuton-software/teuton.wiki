Supose we have this
```ruby
target 'Exist user obiwan'
goto :host1, :exec => 'id obiwan'
```

Then, use `expect` keyword to check command ouput. Let's see some examples:
```ruby
expect 'obiwan' # Expect ouput contains obiwan text
```

---

Other expect keywords:
```ruby
expect /Obiwan|obi-wan/ # Expect Obiwan or obi-wan
expect_one 'obiwan'   # Expect only one line
expect_none 'obiwan'  # Expect no line with text  
```

> With `expect` keyword, we compare the obtained result with the expected one. This comparation process is registered into final report.

---

## Expert

After every execution keyword (`goto`, or `run`), we get command outputs and save it into `result` object. So we can ask to `result` to create more complex evaluations.

For example, if we have this execution
```ruby
target 'Exist user vader'
goto :host1, :exec => 'id vader'
```

Then we check with
```ruby
expect result.find("vader").count.eq(1)
expect result.find(/Darth|darth/).find(/Vader|vader/).count.eq(1)
```
