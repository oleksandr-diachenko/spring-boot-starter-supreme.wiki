Supreme also have some validations. On the startup of the application Supreme will check that variable indexes in range of method parameters. And will check that method returns some value if template requires it.
```java
    @LogDebug(message = "Value {1} has been printed and returned {retVal}")
    public void print(String message) {
        // logic
    }
```
This code will be checked and thrown exception on startup.