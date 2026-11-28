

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


Roots
=====

   Calculates the roots of a polynomial given its coefficients.
   Mathematically, this can be represented as:

   .. math::

      P(x) = 0

   where P(x) is the polynomial.
   
   .. code-block:: csharp

      Complex[] Roots(double[] Coeffs)
      Complex[] Roots(Complex[] Coeffs)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *Coeffs*:   The coefficients of the polynomial, ordered from the highest degree to the constant term.

returns

   An array of Complex numbers representing the roots of the polynomial.

.. admonition:: Example 

   .. math::

      P(x) = 2x^5 + 3x^4 + 5x^3 + 2x^2 + 7x + 4

   In this example, we find the roots of the polynomial represented by the coefficients { 2, 3, 4, 2, 7, 4 }.
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver;
       using static SepalSolver.Math;
   
       // Example of finding roots of a polynomial
       double[] Coeffs = [2, 3, 4, 2, 7, 4];
       Complex[] roots = Roots(Coeffs);
       // Print the result
       Console.WriteLine($"Roots:\n {string.Join("\n ", roots)}");
   
   

Ouput

   
   .. code-block:: text

      Roots:
        -0.5854 + 0.0000i 
         0.5737 - 1.0415i 
         0.5737 + 1.0415i 
        -1.0310 - 1.1635i 
        -1.0310 + 1.1635i 

   <terminal>
   Roots:
   -0.5854 + 0.0000i
   0.5737 - 1.0415i
   0.5737 + 1.0415i
   -1.0310 - 1.1635i
   -1.0310 + 1.1635i
   </terminal>

.. note::

   The coefficients can be real or complex.

.. admonition:: Example 

   .. math::

      \begin{array}{rcl}
      P(x) &=& (5 + 2i)x^4 + (3 + 7i)x^3 + (5 + 8i)x^2 + (3 + 7i)x + (7 + 4i)
      \end{array}
   
   In this example, we find the roots of the polynomial with complex coefficients.
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver;
       using static SepalSolver.Math;
   
       // Example of finding roots of a polynomial with complex coefficients
       Complex[] Coeffs = [new(5, 2), new(3, 7), new(5, 8), new(3, 7), new(7, 4)];
       Complex[] roots = Roots(Coeffs);
   
       // Print the result
       Console.WriteLine($"Roots:\n {string.Join("\n ", roots)}");
   
   

Ouput

   
   .. code-block:: text

      Roots:
         0.2097 + 0.7705i 
        -0.7572 + 0.6704i 
        -0.7626 - 0.9963i 
         0.3102 - 1.4446i 

   <terminal>
   Roots:
   0.2097 + 0.7705i
   -0.7572 + 0.6704i
   -0.7626 - 0.9963i
   0.3102 - 1.4446i
   </terminal>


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

   
   .. code-block:: text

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

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Example of performing polynomial convolution
       double[] Polynomial = [ 1, 2, 3 ];
       double[] Multiplier = [ 1, 1 ];
       double[] Product = Conv(Polynomial, Multiplier);
       // Print the result
       Console.WriteLine($"Product: {string.Join(", ", Product)}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   Product: 1, 3, 5, 3
   </terminal>

.. admonition:: Example 

   .. math::

      P(x) = (2+3i)x^2 + (5-i)x + 3+7i,~ M(x) = (-3+2i)x + 2-i

   In this example, we perform polynomial convolution on two polynomials.
   The first polynomial is represented by the coefficients :math:`[2+3i, 5-i, 3+7i]` and the second polynomial by :math:`[-3+2i, 2-i]`.
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Example of performing polynomial convolution
       Complex[] Polynomial = [ new(2,3), new(5,-1), new(3,7) ];
       Complex[] Multiplier = [ new(-3,2), new(2,-1) ];
       var Product = Conv(Polynomial, Multiplier);
       // Print the result
       Console.WriteLine($"Product: {string.Join(", ", Product)}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   Product: -12 - 5i ,  -6 + 17i, -14 - 22i,  13 + 11i
   </terminal>
