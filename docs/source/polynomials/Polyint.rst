

Polyint
=======

   Calculates the analytical integral (antiderivative) of a polynomial.
   Mathematically, for a polynomial:

   .. math::

      P(x) = a_N x^N + ... + a_1 x + a_0

   The integral is defined as:

   .. math::

      \int P(x) dx = \frac{a_N}{N+1} x^{N+1} + ... + \frac{a_0}{1} x + C

*Parameters:*
   *coefficients*:   An array containing the coefficients of the polynomial, starting with the highest degree term.
   *C*:   The constant of integration. Default is 0.

returns

   An array containing the coefficients of the integrated polynomial, starting with the highest degree term.

.. admonition:: Example 

   .. math::

      P(x) = 3x^2 + 2x + 1, ~ C = 10
      Calculation: \int P(x) dx = (3/3)x^3 + (2/2)x^2 + (1/1)x + 10 = x^3 + x^2 + x + 10
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
   
       // Example of integrating a polynomial
       double[] coefficients = { 3, 2, 1 };
       double C = 10;
       double[] integral = Polyint(coefficients, C);
   
       // Print the result
       Console.WriteLine($"Integral Coefficients: {string.Join(", ", integral)}");
   
   

Ouput

   
   .. code-block:: text

      Integral Coefficients: 1, 1, 1, 10

   <terminal>
   Integral Coefficients: 1, 1, 1, 10
   </terminal>
