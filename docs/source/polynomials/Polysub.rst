

Polysub
=======

   Subtracts the second polynomial from the first polynomial (poly1 - poly2).
   Mathematically, if P(x) and Q(x) are two polynomials, this calculates:

   .. math::

      R(x) = P(x) - Q(x)

   The subtraction is performed by subtracting coefficients of the same degree.

*Parameters:*
   *poly1*:   The coefficients of the minuend polynomial, starting with the highest degree term.
   *poly2*:   The coefficients of the subtrahend polynomial, starting with the highest degree term.

returns

   An array containing the coefficients of the resulting polynomial, starting with the highest degree term.

.. admonition:: Example 

   .. math::

      P(x) = 2x^2 + 5x + 8, ~ Q(x) = 1x^2 + 3x + 2

   In this example, we subtract a 2nd-degree polynomial from another 2nd-degree polynomial.
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Example of subtracting polynomials
       double[] poly1 = { 2, 5, 8 }; 
       double[] poly2 = { 1, 3, 2 }; 
       double[] result = Polysub(poly1, poly2);
   
       // Print the result
       Console.WriteLine($"Resulting Coefficients: {string.Join(", ", result)}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   Resulting Coefficients: 1, 2, 6
   </terminal>
