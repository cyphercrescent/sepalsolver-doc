

Polyder
=======

   Calculates the nth-order derivative of a polynomial.
   Mathematically, for a polynomial:

   .. math::

      P(x) = a_N x^N + a_{N-1} x^{N-1} + ... + a_1 x + a_0

   The first derivative is defined as:

   .. math::

      P'(x) = N a_N x^{N-1} + (N-1) a_{N-1} x^{N-2} + ... + a_1

*Parameters:*
   *coefficients*:   An array containing the coefficients of the polynomial, starting with the highest degree term.
   *n*:   The order of the derivative to compute. Default is 1.

returns

   An array containing the coefficients of the nth derivative, starting with the highest degree term.

.. admonition:: Example 

   .. math::

      P(x) = 3x^3 + 4x^2 + 2x + 5, ~ n = 1
      Calculation: P'(x) = (3*3)x^2 + (4*2)x + 2 = 9x^2 + 8x + 2
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Example of differentiating a polynomial
       double[] coefficients = { 3, 4, 2, 5 };
       int n = 1;
       double[] derivative = Polyder(coefficients, n);
   
       // Print the result
       Console.WriteLine($"Derivative Coefficients: {string.Join(", ", derivative)}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   Derivative Coefficients: 9, 8, 2
   </terminal>
