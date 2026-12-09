Gamma
=====

Computes the Gamma function Γ(z), which generalizes the factorial function to real and complex numbers.
This method evaluates the Gamma function Γ(x), for a given real positive numbers or complex numbers.

.. code-block:: csharp

double Gamma(double z)
Complex Gamma(Complex z)
Matrix Gamma(Matrix x)
ColVec Gamma(ColVec x)
RowVec Gamma(RowVec x)
SparseMatrix Gamma(SparseMatrix x)
SparseColVec Gamma(SparseColVec x)
SparseRowVec Gamma(SparseRowVec x)
double Gamma(double z, double tolerance = 1e-10)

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
Line 9: ; expected

**Parameters:**

* ``z``: The input value (real or complex). For positive integers, Γ(n) = (n-1)!.

**Returns:**

The value of the Gamma function at z.

.. admonition:: Example

   Compute Γ(4) (equivalent to 3!):
   
   .. math::
      
      \Gamma(4) = 6
      
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
      
      // compute Gamma(4)
      double result = Gamma(4);
      
      // display the result
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      6
   
   <terminal>
      
      6.0000
   </terminal>

