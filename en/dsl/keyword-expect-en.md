# expect

```ruby
    expect result.eq(1)
    expect result.find!("obiwan").count!.eq(1)
    expect result.find!("obiwan").find!("kenobi").count!.eq(1), :weight => 2.0
```

* After every remove command execution (`goto :host1, :exec => 'id obiwan'`), we obtain the results and save this output into `result` object.
* With `expect` keyword, we compare the obtained result with the expected one. This comparation is saved to be included into the final report.
