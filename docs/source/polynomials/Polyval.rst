

Polyval
=======

   Evaluates a polynomial at a specific value x.
   Mathematically, for a polynomial:

   .. math::

      P(x) = a_N x^N + a_{N-1} x^{N-1} + ... + a_1 x + a_0

   This method computes the value P(v) where v is the input value.

*Parameters:*
   *coefficients*:   An array containing the coefficients of the polynomial, starting with the highest degree term.
   *x*:   The value at which to evaluate the polynomial.

returns

   A double representing the result of the polynomial evaluation.

.. admonition:: Example 

   .. math::

      P(x) = 3x^2 + 2x + 1, ~ x = 2
      Evaluation: 3(2)^2 + 2(2) + 1 = 12 + 4 + 1 = 17
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
   
       // Example of evaluating a polynomial
       double[] coefficients = [3, 2, 1];
       double x = 2;
       double result = Polyval(coefficients, x);
   
       // Print the result
       Console.WriteLine($"Result at x={x}: {result}");
   
   

Ouput

   
   .. code-block:: text

      Result at x=2: 17

   <terminal>
   Result at x=2: 17
   </terminal>
