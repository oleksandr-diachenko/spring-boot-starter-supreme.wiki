To use Spring Boot Starter Supreme in your project, add the dependency to your pom.xml file:

```xml
<dependency>
    <groupId>com.github.oleksandr-diachenko</groupId>
    <artifactId>spring-boot-starter-supreme</artifactId>
    <version>1.0.0</version>
</dependency>
```


After that you will be able to use annotation on methods:
```java
    @LogDebug
    public void print(String message) {
        // logic
    }
    
    @LogDebug(message = "The sum of two numbers {a} and {b} is {retVal}")
    public int sum(int a, int b) {
        return super.sum(a, b);
    }
```