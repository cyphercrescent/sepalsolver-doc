

Conv
====

   Performs polynomial convolution (multiplication) of two polynomials and returns the resulting polynomial.
   Mathematically, this can be represented as:
   .. math::
   C(x) = P(x) \times M(x)
   where P(x) is the first polynomial, M(x) is the second polynomial, and C(x) is the resulting polynomial.
   
   .. code-block:: csharp
   double[] Conv(double[] Polynomial, double[] Multiplier)
   Complex[] Conv(Complex[] Polynomial, Complex[] Multiplier)
   
   

Ouput

   
   .. terminal::
   
   ❌ Syntax Error in Documentation:
   Line 1: ; expected
   Line 2: ; expected

*Parameters:*
   *Polynomial*:   The coefficients of the first polynomial.
   *Multiplier*:   The coefficients of the second polynomial.

returns

   An array containing the coefficients of the resulting polynomial.

.. admonition:: Example 

   .. math::
   P(x) = x^2 + 2x + 3,~ M(x) = x + 1
   In this example, we perform polynomial convolution on two polynomials.
   The first polynomial is represented by the coefficients :math:`[1, 2, 3]` and the second polynomial by :math:`[1, 1]`.
   
   .. code-block:: csharp
   
       // Example of performing polynomial convolution
       double[] Polynomial = [ 1, 2, 3 ];
       double[] Multiplier = [ 1, 1 ];
       double[] Product = Conv(Polynomial, Multiplier);
       // Print the result
       Console.WriteLine($"Product: {string.Join(", ", Product)}");
   
   

Ouput

   
   .. terminal::
   
      Product: 1, 3, 5, 3

.. admonition:: Example 

   .. math::
   P(x) = (2+3i)x^2 + (5-i)x + 3+7i,~ M(x) = (-3+2i)x + 2-i
   In this example, we perform polynomial convolution on two polynomials.
   The first polynomial is represented by the coefficients :math:`[2+3i, 5-i, 3+7i]` and the second polynomial by :math:`[-3+2i, 2-i]`.
   
   .. code-block:: csharp
       // Example of performing polynomial convolution
       Complex[] Polynomial = [ new(2,3), new(5,-1), new(3,7) ];
       Complex[] Multiplier = [ new(-3,2), new(2,-1) ];
       var Product = Conv(Polynomial, Multiplier);
       // Print the result
       Console.WriteLine($"Product: {string.Join(", ", Product)}");
   
   

Ouput

   
   .. terminal::
   
      Product: -12.0000 - 5.0000i ,  -6.0000 + 17.0000i, -1.4000e+01 - 2.2000e+01i,  13.0000 + 11.0000i
