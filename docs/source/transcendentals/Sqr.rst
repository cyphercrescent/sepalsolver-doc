

Sqr
===

   Calculates the square of a specified number.
   This method returns the result of multiplying the input value by itself (x * x).
   
   .. code-block:: csharp

      double Sqr(double x)
      AutoDiff Sqr(AutoDiff x)
      Complex Sqr(Complex x)
      Matrix Sqr(Matrix x)
      ColVec Sqr(ColVec x)
      RowVec Sqr(RowVec x)
      SparseMatrix Sqr(SparseMatrix x)
      SparseColVec Sqr(SparseColVec x)
      SparseRowVec Sqr(SparseRowVec x)
   
   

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
   *x*:   The number to be squared.

returns

   The square of x (x * x). Returns positive infinity if the result overflows.

.. admonition:: Example 

   Calculate the square of a positive number:
   
   .. code-block:: csharp

       // Create a double value
       double value = 5.0;
       
       // Calculate the square
       double result = Sqr(value);
   
       // Output the result
       console.writeline($"The square is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 8: The name 'console' does not exist in the current context
