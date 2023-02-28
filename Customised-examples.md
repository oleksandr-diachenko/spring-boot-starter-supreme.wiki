Here is some example for customisation:

```properties
supreme.template.ret-val=outputValue
supreme.template.prefix=[[
supreme.template.suffix=]]
```

```java
    @LogDebug(message = "[[outputValue]] is the sum of two numbers [[b]] and [[a]]")
    public int sum(int a, int b) {
        return super.sum(a, b);
    }
```