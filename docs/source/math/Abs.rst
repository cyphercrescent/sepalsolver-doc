Abs
===

Calculates the absolute value of an input.
This method returns the absolute value of the given input, which is the non-negative value of the input without regard to its sign.

.. code-block:: csharp

   int Abs(int x)
   double Abs(double x)
   double Abs(Complex x)
   Matrix Abs(Matrix x)
   ColVec Abs(ColVec x)
   RowVec Abs(RowVec x)
   SparseMatrix Abs(SparseMatrix x)
   SparseColVec Abs(SparseColVec x)
   SparseRowVec Abs(SparseRowVec x)

**Parameters:**

* ``x``: The scalar, complex number, vector, or matrix to evaluate.

**Returns:**

The computed absolute value, complex magnitude, or transformed collection.

.. admonition:: Example

   .. code-block:: csharp
   
      // 1. Scalar &amp; Complex
      double val = -12.34;
      Console.WriteLine($"Abs(val) = {Abs(val)}");
      
      Complex z = new(3, -4);
      Console.WriteLine($"Abs(z) = {Abs(z)}");
      
      // 2. Dense Vector &amp; Matrix
      ColVec v = new([ -1.0, 2.5, -7.2 ]);
      Console.WriteLine($"Abs(v) = {Abs(v)}");
      
      Matrix A = new([
          [-1.5,  2.0],
          [ 3.2, -4.8]
      ]);
      Console.WriteLine($"Abs(A) = {Abs(A)}");
      
      // 3. Sparse Matrix
      SparseMatrix S = SparseMatrix.Eye(1000) * -5.0;
      Console.WriteLine($"Abs(S) = {Abs(S)}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 12: The call is ambiguous between the following methods or properties: 'SepalSolver.Matrix.Matrix(System.Collections.Generic.List<double[]>)' and 'SepalSolver.Matrix.Matrix(System.ReadOnlySpan<double[]>)'
   
