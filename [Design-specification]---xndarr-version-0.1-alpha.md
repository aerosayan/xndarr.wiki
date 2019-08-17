# Glossary
* ndarray - N dimensional array.
* vecexpr - Vector expression.
* LHS,RHS - Left and right hand side of a particular binary operation respectively.

# Requirements

* **Lazy and eager evaluation support.**

  * The implementation is expected to be data oriented, simple and built using lean methodology. Thus instead of a 
    full ndarray implementation, we are expecting a simple static_vector based implementation first.

  * Both lazy and eager evaluation support is necessary. The lazy evaluation will be for formation of the expressions.      The eager/greedy evaluation is required to ensure the user can override the lazy evaluation and force the compiler to execute the required expressions. 

  * A flag is required in the ndarray which will identify if the array expression has been executed or not ; but that   unfortunately may lead to runtime evaluation and branch mispredictions. The best option would be to ensure that the expression template engine is able to identify which portion of the code needs to be pre-calculated and stored for future calculations for performance boost. 

  * If the ndarray invokes it's assignment operator (=), then store the result in it after triggering either of the 
    following,
     * For vecexpr - Evaluation of the RHS vecexpr.
     * For std container - Data transfer(copy/reference/move) from the RHS ndarray or any other C++ container
       accessible by the [ ] operator.
     * For scalar - Setting every index element of the LHS ndarray to the scalar. 

  *  SIMD vectorization is required for basic binary operations. However modulo may require advanced techniques.

  *  SIMD vectorization routines specifically needed for a particular datatype and SIMD intrinsic set etc. needs to be 
     automatically handled, at compile time, for best result.

  * Proper operator precedence is expected to be supported.

  * 
