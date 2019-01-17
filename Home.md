Welcome to the java-standard wiki!
1. What is the best practice around “effectively final”?

```Since the local variables are “effectively final”, do not declare the variables as final. Less code to type. Less weight to read.```

2. What is the best practice around block lambdas and expression lambdas?

```Avoid using block lambdas and try to use expression lambdas. If the logic is complicated, write a separate method and have an expression that merely invokes that method as the lambda expression.```

3. What is the best practice around functional interfaces?

```
Learn java.util.function package and see if there is a functional interface in there that has the semantics that you are looking for and if yes, do not write your own functional interface. Also, if you do end up writing your own functional interface, use the @ FunctionInterface annotation to protect yourself from adding a second method.
```

4. What is the best practice around Optionals?

```
- Optional return values should never be null
- Another best practice around Optionals is to use the orElse methods a lot. Lean towards the orElse pattern
- For public return types, do not use nulls. Use Optionals instead.
- Best practice to use default methods on interface instead of factory class like List.of , Set.of etc
- And the reason for the Optional never ever being allowed to be null is that if the optional is null, then you cannot run the orElse methods on it. 
- The following defaulting of the Optional to null defeats the orElse methods in that a null pointer gets thrown and the orElse behavior never kicks in.
```
