Rules
* Optional should only be used for return types …not parameters and not fields.
* You should not simply call get(): Simply calling get() without checking isPresent() first is likely to lead to a null pointer at some point
* There is Probably a More Elegant Way: The isPresent() combined with get() certainly does the trick…, You can use orElse to give an alternative value in the case that it’s null

