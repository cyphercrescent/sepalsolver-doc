

Polyadd
=======

   Adds two polynomials represented by their coefficient arrays.
   Mathematically, if P(x) and Q(x) are two polynomials, this calculates:

   .. math::

      R(x) = P(x) + Q(x)

   The addition is performed by summing the coefficients of the same degree.

*Parameters:*
   *poly1*:   The coefficients of the first polynomial, starting with the highest degree term.
   *poly2*:   The coefficients of the second polynomial, starting with the highest degree term.

returns

   An array containing the coefficients of the resulting polynomial, starting with the highest degree term.

.. admonition:: Example 

   .. math::

      P(x) = 1x^2 + 0x + 5, ~ Q(x) = 3x + 2

   In this example, we add a 2nd-degree polynomial to a 1st-degree polynomial.
   The input arrays would be { 1, 0, 5 } and { 3, 2 }.
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
   
       // Example of adding two polynomials
       double[] poly1 = [1, 0, 5]; // x^2 + 5
       double[] poly2 = [3, 2];    // 3x + 2
       double[] result = Polyadd(poly1, poly2);
   
       // Print the result
       Console.WriteLine($"Resulting Coefficients: {string.Join(", ", result)}");
   
   

Ouput

   
   .. code-block:: text

      Resulting Coefficients: 1, 3, 7

   <terminal>
   Resulting Coefficients: 1, 3, 7
   </terminal>
