

Floor
=====

   Returns the largest integer less than or equal to the specified number.
   This method rounds down to the nearest integer, always moving toward negative infinity regardless of the sign of the input.
   
   .. code-block:: csharp

      double Floor(double x)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected

*Parameters:*
   *x*:   The double-precision floating-point number to floor.

returns

   The largest integer less than or equal to x. If x is already an integer, returns x unchanged.

.. admonition:: Example 

   Floor a positive decimal number:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a positive decimal value
       double value = 4.7;
       
       // Calculate the floor
       double result = Floor(value);
   
       // Output the result
       console.writeline($"The floor is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 12: The name 'console' does not exist in the current context

   <terminal>
   4
   </terminal>
