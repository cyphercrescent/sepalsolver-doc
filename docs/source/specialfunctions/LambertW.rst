LambertW
========

Computes the Lambert W function (also known as the product logarithm) W_n(x), which is the inverse function of f(w) = w * e^w.
The Lambert W function has multiple branches, where n specifies the branch number. The principal branch (n=0) is defined for x >= -1/e, and the -1 branch (n=-1) is defined for -1/e <= x < 0. This function appears in various mathematical contexts including delay differential equations, quantum field theory, and combinatorics.

.. code-block:: csharp

   double LambertW(double x)
   ColVec LambertW(ColVec x)
   AutoDiff LambertW(AutoDiff x)
   Matrix LambertW(Matrix x)
   ColVec LambertW(ColVec x)
   RowVec LambertW(RowVec x)
   SparseMatrix LambertW(SparseMatrix x)
   SparseColVec LambertW(SparseColVec x)
   SparseRowVec LambertW(SparseRowVec x)
   dynamic LambertW(int n, double x)
   Complex LambertW(int n, Complex x)
   AutoDiff LambertW(int n, AutoDiff x)
   double LambertW(double n, double x)
   Complex LambertW(double n, Complex x)

**Parameters:**

* ``n``: The branch number of the Lambert W function. Typically 0 (principal branch) or -1 (secondary branch for negative arguments).
* ``x``: The argument at which to evaluate the Lambert W function. For branch 0: x >= -1/e ≈ -0.368. For branch -1: -1/e <= x < 0.

**Returns:**

The value of the Lambert W function W_n(x) evaluated at x for the specified branch n. Returns a double-precision floating-point number.

.. admonition:: Example

   Compute the Lambert W function principal branch at x = 1.0:
   
   .. code-block:: csharp
   
      // Define the branch and argument
      double n = 0;
      double x = 1.0;
      
      // Calculate the Lambert W function
      double result = LambertW(n, x);
      
      // Output the result
      Console.WriteLine($"W_0(1.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 6: Argument 1: cannot convert from 'double' to 'int'
   
.. admonition:: Example

   Compute the Lambert W function -1 branch at x = -0.2:
   
   .. code-block:: csharp
   
      // Define the branch and argument
      double n = -1;
      double x = -0.2;
      
      // Calculate the Lambert W function
      double result = LambertW(n, x);
      
      // Output the result
      Console.WriteLine($"W_{{-1}}(-0.2) = {result}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 6: Argument 1: cannot convert from 'double' to 'int'
   
