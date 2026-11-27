

Sqrt
====

   Calculates the square root of a specified number.
   This method returns the positive square root of the input value. For negative inputs, the result is NaN (Not a Number).
   
   .. code-block:: csharp

      double Sqrt(double x)
      AutoDiff Sqrt(AutoDiff x)
      Complex Sqrt(Complex x)
      Matrix Sqrt(Matrix x)
      ColVec Sqrt(ColVec x)
      RowVec Sqrt(RowVec x)
      SparseMatrix Sqrt(SparseMatrix x)
      SparseColVec Sqrt(SparseColVec x)
      SparseRowVec Sqrt(SparseRowVec x)
   
   

Ouput

   
   .. code-block:: text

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

*Parameters:*
   *x*:   The number whose square root is to be calculated. Must be non-negative for real results.

returns

   The positive square root of x. Returns NaN if x is negative, and positive infinity if x is positive infinity.

.. admonition:: Example 

   Calculate the square root of a positive number, 25:
   
   .. code-block:: csharp

       // Create a double value
       double value = 25.0;
       
       // Calculate the square root
       double result = Sqrt(value);
   
       // Output the result
       console.writeline($"The square root is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 8: The name 'console' does not exist in the current context
