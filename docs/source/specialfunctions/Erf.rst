Erf
===

Computes the error function erf(x), which is defined as the integral (2/√π) ∫₀ˣ e^(-t²) dt.
The error function is fundamental in probability theory, statistics, and physics. It is closely related to the cumulative distribution function of the normal distribution and appears in solutions to the heat equation and diffusion processes. The function is odd (erf(-x) = -erf(x)) and approaches ±1 as x approaches ±∞.

.. code-block:: csharp

double Erf(double x)
Complex Erf(Complex x)
Matrix Erf(Matrix x)
ColVec Erf(ColVec x)
RowVec Erf(RowVec x)
SparseMatrix Erf(SparseMatrix x)
SparseColVec Erf(SparseColVec x)
SparseRowVec Erf(SparseRowVec x)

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

* ``x``: The argument at which to evaluate the error function. Can be any real number.

**Returns:**

The value of the error function erf(x) evaluated at x. Returns a double-precision floating-point number in the range (-1, 1) or one-dimensional or two dimensional array.

.. admonition:: Example

   Compute the error function at x = 0.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
        
      // Define the argument
      double x = 0.0;
      
      // Calculate the error function
      double result = Erf(x);
      
      // Output the result
      Console.WriteLine($"erf(0.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      erf(0.0) = 0
   
   <terminal>
      erf(0.0) = 0.000000
   </terminal>

.. admonition:: Example

   Compute the error function at x = 1.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
       
      // Define the argument
      double x = 1.0;
      
      // Calculate the error function
      double result = Erf(x);
      
      // Output the result
      Console.WriteLine($"erf(1.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      erf(1.0) = 0.8427007900291826
   
   <terminal>
      erf(1.0) = 0.842701
   </terminal>

