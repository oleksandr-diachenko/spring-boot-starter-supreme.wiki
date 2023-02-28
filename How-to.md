To be able to log method you need to annotate method with one or several annotations:
```java
@LogInfo
@LogDebug
@LogTrace
@LogWarn
@LogError
```
```java
    @LogDebug
    public void print(String message) {
        // logic
    }
```
Logging message template will be taken from configuration.

You can also provide custom message via `message` attribute of the annotations.
```java
    @LogDebug(message = "The sum of two numbers {a} and {b} is {retVal}")
    public int sum(int a, int b) {
        return super.sum(a, b);
    }
```
Supreme will match variable names with method parameter names and additionally will put return value to {retVal} variable.<br><br>
Also it's not required to place variables in the same sequence as method parameters. You even able to log some of the parameters if you are not require to log all of them.