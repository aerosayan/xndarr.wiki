# Glossary
* ndarray - N dimensional array.
* vecexpr - Vector expression.
* LHS,RHS - Left and right hand side of a particular binary operation respectively.

# Requirements

* **Lazy and eager evaluation support.**

  * Both lazy and eager evaluation support is necessary. The lazy evaluation will be for formation of the expressions.      The eager evaluation is required to ensure the user can override the lazy evaluation and force the compiler to execute the required expressions. 

  * A flag is required in the ndarray which will identify if the array expression has been executed or not.

  * If the ndarray invokes it's assignment operator (=), then store the result in it after triggering either of the 
    following,
     * For vecexpr - Evaluation of the RHS vecexpr.
     * For std container - Data transfer(copy/reference/move) from the RHS ndarray or any other C++ container
       accessible by the [ ] operator.
     * For scalar - Setting every index element of the LHS ndarray to the scalar. 

