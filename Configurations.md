Supreme allows you to override templates for variables and default messages:

```properties
supreme.template.ret-val=retVal - Name of return value variable
supreme.template.prefix={ - Prefix for variables
supreme.template.suffix=} - Suffix for variables
```

```properties
supreme.message.in-out=Method: '{method}' was called with parameters: {params} and returned: {retVal} - Message which will be used for method which contains parameters and returned value
supreme.message.in=Method: '{method}' was called with parameters: {params} - Message which will be used with method which contains only parameters
supreme.message.out=Method: '{method}' returned: {retVal} - Message which will be used with method which contains only returned value
```
Require naming for default messages: <br>
`{method}` for method name logging <br>
`{params}` for method parameters logging <br>
`{retVal}` for method return value logging