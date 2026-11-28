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

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``Coeffs``: The coefficients of the polynomial, ordered from the highest degree to the constant term.

**Returns:**

An array of Complex numbers representing the roots of the polynomial.

.. admonition:: Example

      .. math::
         P(x) = 2x^5 + 3x^4 + 5x^3 + 2x^2 + 7x + 4
   In this example, we find the roots of the polynomial represented by the coefficients { 2, 3, 4, 2, 7, 4 }.
   
   .. code-block:: csharp
   
      // Example of finding roots of a polynomial
      double[] Coeffs = [2, 3, 4, 2, 7, 4];
      Complex[] roots = Roots(Coeffs);
      // Print the result
      Console.WriteLine($"Roots:\n {string.Join("\n ", roots)}");
   
   

Ouput

   
   .. code-block::
   
      Roots:
       <-0.5853939911875343; 0>
       <0.5736673639736176; -1.0414970679334938>
       <0.5736673639736176; 1.0414970679334938>
       <-1.0309703683798506; -1.1634522185766352>
       <-1.0309703683798506; 1.1634522185766352>
   
.. note::

   The coefficients can be real or complex.

.. admonition:: Example

   .. math::
      \begin{array}{rcl}
      P(x) &=& (5 + 2i)x^4 + (3 + 7i)x^3 + (5 + 8i)x^2 + (3 + 7i)x + (7 + 4i)
      \end{array}
      
   In this example, we find the roots of the polynomial with complex coefficients.
   
   .. code-block:: csharp
   
      // Example of finding roots of a polynomial with complex coefficients
      Complex[] Coeffs = [new(5, 2), new(3, 7), new(5, 8), new(3, 7), new(7, 4)];
      Complex[] roots = Roots(Coeffs);
      
      // Print the result
      Console.WriteLine($"Roots:\n {string.Join("\n ", roots)}");
   
   

Ouput

   
   .. code-block::
   
      Roots:
       <0.20965022666202415; 0.7704839816080951>
       <-0.7572351037257328; 0.6704424194328992>
       <-0.7625951645937085; -0.9962891401169348>
       <0.31018004165741714; -1.444637260924059>
   
