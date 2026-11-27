

Max
===

   Returns the larger of two or more real or, floating-point number or maximum among elelments of a vector or matrices.
   This method compares two integer values and returns the one with the greater value.
   
   .. code-block:: csharp

      int Max(int A, int B)
      Max(double A, double B)
      Complex Max(Complex A, Complex B)
      Complex Max(Complex A, Complex B)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: Invalid expression term 'double'
      Line 2: Syntax error, ',' expected
      Line 2: Invalid expression term 'double'
      Line 2: Syntax error, ',' expected
      Line 2: ; expected
      Line 3: ; expected
      Line 4: ; expected

*Parameters:*
   *A*:   The first scalar, array or matrix to compare.
   *B*:   The second scaler, array or matrix to compare.

returns

   The maximum number from two or more given vectors or matrices. If A and B are equal, returns either value.

.. admonition:: Example 

   Find the maximum of two positive integers:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create two integer values
       int valueA = 15;
       int valueB = 23;
       
       // Find the maximum
       int result = Max(valueA, valueB);
   
       // Output the result
       console.writeline($"The maximum is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 13: The name 'console' does not exist in the current context

   <terminal>
   23
   </terminal>

.. admonition:: Example 

   Find the element-wise maximum of two 2x2 matrices:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create first 2x2 matrix
       Matrix A = new Matrix(new double[,] {
           { 1, 8 },
           { 5, 2 }
       });
       
       // Create second 2x2 matrix
       Matrix B = new Matrix(new double[,] {
           { 3, 4 },
           { 1, 7 }
       });
       
       // Find element-wise maximum
       Matrix result = Max(A, B);
   
       // Output the result
       console.writeline($"The maximum is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 21: The name 'console' does not exist in the current context

   <terminal>
   3 8
   5 7
   </terminal>
