

Deconv
======

   Performs polynomial deconvolution (division) of two polynomials and returns the quotient and remainder.
   Mathematically, this can be represented as:

   .. math::

      P(x) = D(x) \times Q(x) + R(x)

   where P(x) is the dividend polynomial, D(x) is the divisor polynomial, Q(x) is the quotient polynomial, and R(x) is the remainder polynomial.
   
   .. code-block:: csharp

      (double[] Quotient, double[] Remainder) Deconv(double[] Polynomial, double[] Divisor)
      (Complex[] Quotient, Complex[] Remainder) Deconv(Complex[] Polynomial, Complex[] Divisor)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *Polynomial*:   The coefficients of the dividend polynomial (numerator).
   *Divisor*:   The coefficients of the divisor polynomial (denominator).

returns

   A tuple containing two arrays:
   - Quotient: The coefficients of the quotient polynomial.
   - Remainder: The coefficients of the remainder polynomial.

.. admonition:: Example 

   .. math::

      P(x) = x^5 + 2x^4 + 3x^3 + 4x^2 + 5x + 6,~ D(x) = x^2 + 2x + 3

   In this example, we perform polynomial deconvolution on two polynomials.
   The dividend polynomial is represented by the coefficients { 1, 2, 3, 4, 5, 6 } and the divisor polynomial by { 1, 2, 3 }.
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Example of performing polynomial deconvolution
       double[] Polynomial = [1, 2, 3, 4, 5, 6];
       double[] Divisor = [1, 2, 3];
       var result = Deconv(Polynomial, Divisor);
       // Print the result
       Console.WriteLine($"Quotient: {string.Join(", ", result.Quotient)}");
       Console.WriteLine($"Remainder: {string.Join(", ", result.Remainder)}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   Quotient: 1, 0, 0, 4
   Remainder: 0, 0, 0, 0, -3, -6
   </terminal>

.. note::

   Both polynomial and the divisor can be real or complex as demonstrated below

.. admonition:: Example 

   .. math::

      \begin{array}{rcl}
      P(x) &=& (7+3i)x^3 + (9+10i)x^2 + (10+4i)x + (2+7i) \\
      D(x) &=& (3+2i)x^2 + (4+2i)x + (3+i)
      \end{array}
   
   In this example, we perform polynomial deconvolution on two polynomials with complex coefficients.
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Example of performing polynomial deconvolution
       Complex[] P = [new(7,3), new(9,10), new(10,4), new(2,7)], 
       Complex[] D = [new(3,2), new(4,2), new(3,1)];
       (Complex[]Q, Complex[]R) = Deconv(P, D);
   
       // Print the result
       Console.WriteLine("Q = \n" + string.Join(", ", Q)); 
       Console.WriteLine("R = \n" + string.Join(", ", R));
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 7: Bad array declarator: To declare a managed array the rank specifier precedes the variable's identifier. To declare a fixed size buffer field, use the fixed keyword before the field type.
      Line 7: ; expected

   <terminal>
   Q = 
   2.0769 - 0.3846i ,  1.1183 + 1.7160i
   R =
   0.0000 + 0.0000i ,  0.0000 + 0.0000i ,  2.3432 - 6.0237i ,  0.3609 + 0.7337i
   </terminal>
