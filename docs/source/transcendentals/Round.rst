

Round
=====

   Rounds a floating-point number or complex number or each element in a vector or matrix to a specified number of decimal places.
   This method returns a double value rounded to the nearest number with the specified number of decimal places using standard rounding rules (round half to even).
   
   .. code-block:: csharp

      double Round(double x, int decP = 0)
      AutoDiff Round(AutoDiff x, int decP = 0)
      Complex Round(Complex c, int decP = 0)
      Matrix Round(Matrix x, int decP = 0)
      ColVec Round(ColVec x, int decP = 0)
      RowVec Round(RowVec x, int decP = 0)
      SparseMatrix Round(SparseMatrix x, int decP = 0)
      SparseColVec Round(SparseColVec x, int decP = 0)
      SparseRowVec Round(SparseRowVec x, int decP = 0)
   
   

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
   *x*:   The double-precision floating-point number or complex number or each element in a vector or matrix to be rounded.
   *decP*:   The number of decimal places to round to. Default is 0 (rounds to nearest integer). Must be between 0 and 15.

returns

   A double value rounded to the specified number of decimal places.

.. admonition:: Example 

   Round a number, 3.14159 to the nearest integer:
   
   .. code-block:: csharp

       // Create a double value
       double value = 3.14159;
       
       // Round to nearest integer (default behavior)
       double result = Round(value, 0);
   
       // Output the result
       console.writeline($"The rounded value is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 9: The name 'console' does not exist in the current context
