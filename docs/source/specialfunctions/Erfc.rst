Erfc
====

Computes the complementary error function erfc(x), which is defined as erfc(x) = 1 - erf(x) = (2/√π) ∫ₓ^∞ e^(-t²) dt.
The complementary error function is widely used in probability theory, statistics, and physics for computing tail probabilities of the normal distribution. It provides better numerical accuracy than computing 1 - erf(x) directly, especially for large positive values of x where erf(x) approaches 1. The function satisfies erfc(0) = 1, erfc(∞) = 0, and erfc(-x) = 2 - erfc(x).

.. code-block:: csharp

double Erfc(double x)
Complex Erfc(Complex x)
Matrix Erfc(Matrix x)
ColVec Erfc(ColVec x)
RowVec Erfc(RowVec x)
SparseMatrix Erfc(SparseMatrix x)
SparseColVec Erfc(SparseColVec x)
SparseRowVec Erfc(SparseRowVec x)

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

* ``x``: The argument at which to evaluate the complementary error function. Can be any real number.

**Returns:**

The value of the complementary error function erfc(x) evaluated at x. Returns a double-precision floating-point number in the range (0, 2). It can also return one-dimensional or two-dimensional array of numbers

.. admonition:: Example

   Compute the complementary error function at x = 0.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
        
      // Define the argument
      double x = 0.0;
      
      // Calculate the complementary error function
      double result = Erfc(x);
      
      // Output the result
      Console.WriteLine($"erfc(0.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      erfc(0.0) = 1
   
   <terminal>
      erfc(0.0) = 1.000000
   </terminal>

.. admonition:: Example

   Compute the complementary error function at x = 1.0:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
       
      // Define the argument
      double x = 1.0;
      
      // Calculate the complementary error function
      double result = Erfc(x);
      
      // Output the result
      Console.WriteLine($"erfc(1.0) = {result}");
   
   

Ouput

   
   .. code-block::
   
      erfc(1.0) = 0.15729920997081737
   
   <terminal>
      erfc(1.0) = 0.157299
   </terminal>

