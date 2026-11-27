

Pow
===

   Raises a real or complex numbers or elements in a vector or matrix to the power of another.
   This method computes the result of raising x to the power n, returning x^n.

.. code-block:: csharp

   Pow(double x, double n)
   Pow(Complex x, double n)
   Pow(double x, Complex n)
   Pow(Complex x, Complex n)

*Parameters:*
   *x*:   The base value.
   *n*:   The exponent value (can be negative, fractional, or zero).

returns

   A value(s) representing x raised to the power n.

.. admonition:: Example 

   Compute 2 raised to the power 3:
   
   .. code-block:: csharp

       // Raise 2 to the power of 3
       double result = Pow(2.0, 3.0);
       Console.WriteLine($"2³ = {result}");
   
   

Ouput

   
   .. code-block:: text

      2³ = 8
