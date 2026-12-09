Laguerre
========

Computes the Laguerre polynomial L_n(x) of degree n at point x.
The Laguerre polynomials are orthogonal polynomials that arise in quantum mechanics (hydrogen atom wavefunctions), mathematical physics, and numerical analysis. They satisfy the recurrence relation L_{n+1}(x) = ((2n+1-x)L_n(x) - nL_{n-1}(x))/(n+1) and are solutions to Laguerre's differential equation.

.. code-block:: csharp

double Laguerre(int n, double x)
Complex Laguerre(int n, Complex x)
Matrix Laguerre(int i, Matrix x)
ColVec Laguerre(int i, ColVec x)
RowVec Laguerre(int i, RowVec x)
SparseMatrix Laguerre(int i, SparseMatrix x)
SparseColVec Laguerre(int i, SparseColVec x)
SparseRowVec Laguerre(int i, SparseRowVec x)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected
Line 3: ; expected
Line 4: ; expected
Line 5: ; expected
Line 6: ; expected
Line 7: ; expected
Line 8: ; expected

**Parameters:**

* ``n``: The degree (order) of the Laguerre polynomial. Must be a non-negative integer (n >= 0).
* ``x``: The argument at which to evaluate the Laguerre polynomial. Can be any real number, though typically used for x >= 0 in physical applications.

**Returns:**

The value of the Laguerre polynomial L_n(x) evaluated at x. Returns a double-precision floating-point number.

.. admonition:: Example

   Compute the Laguerre polynomial of degree 0 at x = 1.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
        
      // Define the degree and argument
      int n = 0;
      double x = 1.0;
      
      // Calculate the Laguerre polynomial
      double result = Laguerre(n, x);
      
      // Output the result
      Console.WriteLine($"L_0(1.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      L_0(1.0) = 1
   
   <terminal>
      L_0(1.0) = 1.000000
   </terminal>

.. admonition:: Example

   Compute the Laguerre polynomial of degree 3 at x = 2.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
       
      // Define the degree and argument
      int n = 3;
      double x = 2.0;
      
      // Calculate the Laguerre polynomial
      double result = Laguerre(n, x);
      
      // Output the result
      Console.WriteLine($"L_3(2.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      L_3(2.0) = -0.3333333333333333
   
   <terminal>
      L_3(2.0) = -0.333333
   </terminal>

