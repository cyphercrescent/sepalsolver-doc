

Polyfit
=======

   Fits a polynomial of degree N to the data points specified by the arrays X and Y.
   Mathematically, this can be represented as finding the coefficients of the polynomial:

   .. math::

      P(x) = a_0 + a_1 x + a_2 x^2 + ... + a_N x^N

   that best fits the given data points (X, Y).

*Parameters:*
   *X*:   The x-coordinates of the data points.
   *Y*:   The y-coordinates of the data points.
   *N*:   The degree of the polynomial to fit.

returns

   An array containing the coefficients of the fitted polynomial, starting with the coefficient of the highest degree term.

.. admonition:: Example 

   .. math::

      X = [1, 2, 3, 4],~ Y = [1, 4, 9, 16],~ N = 2

   In this example, we fit a polynomial of degree 2 to the data points.
   The x-coordinates are represented by the array { 1, 2, 3, 4 } and the y-coordinates by { 1, 4, 9, 16 }.
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Example of fitting a polynomial
       double[] X = { 1, 2, 3, 4 };
       double[] Y = { 1, 4, 9, 16 };
       int N = 2;
       double[] coefficients = Polyfit(X, Y, N);
       // Print the result
       Console.WriteLine($"Coefficients: {string.Join(", ", coefficients)}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   Coefficients: 1, 0, 0
   </terminal>
