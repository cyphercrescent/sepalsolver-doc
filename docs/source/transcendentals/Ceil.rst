

Ceil
====

   Returns the smallest integer greater than or equal to the specified number.
   This method rounds up to the nearest integer, always moving toward positive infinity regardless of the sign of the input.
   
   .. code-block:: csharp

      double Ceil(double x)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected

*Parameters:*
   *x*:   The double-precision floating-point number to ceiling.

returns

   The smallest integer greater than or equal to x. If x is already an integer, returns x unchanged.

.. admonition:: Example 

   Ceiling a positive decimal number:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a positive decimal value
       double value = 4.2;
       
       // Calculate the ceiling
       double result = Ceil(value);
   
       // Output the result
       console.writeline($"The ceiling is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 12: The name 'console' does not exist in the current context

   <terminal>
   5
   </terminal>
