Welcome to the java-standard wiki!
1. What is the best practice around “effectively final”?

```Since the local variables are “effectively final”, do not declare the variables as final. Less code to type. Less weight to read.```

2. What is the best practice around block lambdas and expression lambdas?

```Avoid using block lambdas and try to use expression lambdas. If the logic is complicated, write a separate method and have an expression that merely invokes that method as the lambda expression.```