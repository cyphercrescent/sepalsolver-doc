

Min
===

   Returns the smaller of two 32-bit signed integers.
   This method compares two integer values and returns the one with the lesser value.
   
   .. code-block:: csharp

      int Min(int A, int B)
      double Min(double A, double B)
      Complex Min(Complex A, Complex B)
      Matrix Min(Matrix A, Matrix B)
      Matrix Min(Matrix A, double b)
      Matrix Min(double b, Matrix A)
      ColVec Min(ColVec A, ColVec B)
      ColVec Min(ColVec A, double b)
      ColVec Min(double b, ColVec A)
      RowVec Min(RowVec A, RowVec B)
      RowVec Min(RowVec A, double b)
      RowVec Min(double b, RowVec A)
   
   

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
      Line 10: ; expected
      Line 11: ; expected
      Line 12: ; expected

*Parameters:*
   *A*:   The first integer to compare.
   *B*:   The second integer to compare.

returns

   The smaller of the two input values. If A and B are equal, returns either value.

.. admonition:: Example 

   Find the minimum of two positive integers:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create two integer values
       int valueA = 15;
       int valueB = 23;
       
       // Find the minimum
       int result = Min(valueA, valueB);
   
       // Output the result
       console.writeline($"The minimum is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 13: The name 'console' does not exist in the current context

   <terminal>
   15
   </terminal>
