HermiteH
========

Computes the Hermite polynomial H_n(x) of degree n at point x using the physicists' convention.
The Hermite polynomials are orthogonal polynomials that arise in quantum mechanics (harmonic oscillator wavefunctions), probability theory (Gaussian integrals), and numerical analysis. They satisfy the recurrence relation H_{n+1}(x) = 2xH_n(x) - 2nH_{n-1}(x).

.. code-block:: csharp

double HermiteH(int n, double x)
Complex HermiteH(int n, Complex x)
Matrix HermiteH(int i, Matrix x)
ColVec HermiteH(int i, ColVec x)
RowVec HermiteH(int i, RowVec x)
SparseMatrix HermiteH(int i, SparseMatrix x)
SparseColVec HermiteH(int i, SparseColVec x)
SparseRowVec HermiteH(int i, SparseRowVec x)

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

* ``n``: The degree (order) of the Hermite polynomial. Must be a non-negative integer (n >= 0).
* ``x``: The argument at which to evaluate the Hermite polynomial. Can be any real scalar number or numbers in array or matrix form.

**Returns:**

The value of the Hermite polynomial H_n(x) evaluated at x. Returns a double-precision floating-point number or one dimensional or two dimensional array.

.. admonition:: Example

   Compute the Hermite polynomial of degree 0 at x = 1.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
        
      // Define the degree and argument
      int n = 0;
      double x = 1.0;
      
      // Calculate the Hermite polynomial
      double result = HermiteH(n, x);
      
      // Output the result
      Console.WriteLine($"H_0(1.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      H_0(1.0) = 1
   
   <terminal>
      H_0(1.0) = 1.000000
   </terminal>

.. admonition:: Example

   Compute the Hermite polynomial of degree 3 at x = 2.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
       
      // Define the degree and argument
      int n = 3;
      double x = 2.0;
      
      // Calculate the Hermite polynomial
      double result = HermiteH(n, x);
      
      // Output the result
      Console.WriteLine($"H_3(2.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      H_3(2.0) = 40
   
   <terminal>
      H_3(2.0) = 40.000000
   </terminal>

