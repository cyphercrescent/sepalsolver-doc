LnGamma
=======

Computes the natural logarithm of the gamma function, ln(Γ(x)), for positive real arguments.
The log-gamma function is numerically stable alternative to computing Γ(x) directly, especially for large values of x where Γ(x) would overflow. This function is widely used in statistics, probability theory, and numerical analysis.
It satisfies the functional equation ln(Γ(x+1)) = ln(Γ(x)) + ln(x) and is related to Stirling's approximation for large x.

.. code-block:: csharp

double LnGamma(double x)
Complex LnGamma(Complex x)
Matrix LnGamma(Matrix x)
ColVec LnGamma(ColVec x)
RowVec LnGamma(RowVec x)
SparseMatrix LnGamma(SparseMatrix x)
SparseColVec LnGamma(SparseColVec x)
SparseRowVec LnGamma(SparseRowVec x)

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

* ``x``: The argument at which to evaluate the log-gamma function. Must be a positive real number (x > 0) or one-dimensional or two-dimensional array.

**Returns:**

The value of the natural logarithm of the gamma function ln(Γ(x)) evaluated at x. Returns a double-precision floating-point number or one-dimensional or two-dimensional array of numbers.

.. admonition:: Example

   Compute the log-gamma function at x = 1.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
        
      // Define the argument
      double x = 1.0;
      
      // Calculate the log-gamma function
      double result = LnGamma(x);
      
      // Output the result
      Console.WriteLine($"ln(Γ(1.0)) = {result}");
   
   

Ouput

   
   .. code-block::
   
      ln(Γ(1.0)) = 0
   
   <terminal>
      ln(Γ(1.0)) = 0.000000
   </terminal>

.. admonition:: Example

   Compute the log-gamma function at x = 5.5:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
       
      // Define the argument
      double x = 5.5;
      
      // Calculate the log-gamma function
      double result = LnGamma(x);
      
      // Output the result
      Console.WriteLine($"ln(Γ(5.5)) = {result}");
   
   

Ouput

   
   .. code-block::
   
      ln(Γ(5.5)) = 3.9578139676187165
   
   <terminal>
      ln(Γ(5.5)) = 3.957813
   </terminal>

