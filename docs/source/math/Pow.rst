Pow
===

Raises a real or complex numbers or elements in a vector or matrix to the power of another.
This method computes the result of raising x to the power n, returning x^n.

.. code-block:: csharp

   double Pow(int x, int n)
   double Pow(double x, int n)
   doublePow(double x, double n)
   Complex Pow(Complex x, double n)
   Complex Pow(double x, Complex n)
   Complex Pow(Complex x, Complex n)
   RowVec Pow(double x, RowVec N)
   ColVec Pow(double x, ColVec N)
   Matrix Pow(double x, Matrix N)
   Matrix Pow(Matrix A, int N)
   AutoDiff Pow(AutoDiff x, double n)
   SparseAutoDiff Pow(SparseAutoDiff x, double n)

**Parameters:**

* ``x``: The base value.
* ``n``: The exponent value (can be negative, fractional, or zero).
* ``A``: The square matrix to be raised to the integer power N. When N is negative, A must be invertible.
* ``N``: Scaler exponent value or Collection of exponent values (can be negative, fractional, or zero).

**Returns:**

A value(s) representing x raised to the power n. Some outputes depends on the input type, which can be a scalar, vector, or matrix.

.. admonition:: Example

   Compute 2 raised to the power 3:
   
   .. code-block:: csharp
   
      // Raise 2 to the power of 3
      double result = Pow(2.0, 3.0);
      Console.WriteLine($"2³ = {result}");
   
   

Ouput

   
   .. code-block::
   
      2³ = 8
   
