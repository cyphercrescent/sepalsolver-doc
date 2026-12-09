LegendreP
=========

Computes the Legendre polynomial of degree n evaluated at x.
This method returns the value of the nth Legendre polynomial P_n(x) at the specified point. Legendre polynomials are orthogonal polynomials on the interval [-1, 1] that satisfy the recurrence relation P_0(x) = 1, P_1(x) = x, and (n+1)P_{n+1}(x) = (2n+1)xP_n(x) - nP_{n-1}(x). They are solutions to Legendre's differential equation.

.. code-block:: csharp

   double LegendreP(int n, double x)
   Complex LegendreP(int n, Complex x)
   Matrix LegendreP(int i, Matrix x)
   ColVec LegendreP(int i, ColVec x)
   RowVec LegendreP(int i, RowVec x)
   SparseMatrix LegendreP(int i, SparseMatrix x)
   SparseColVec LegendreP(int i, SparseColVec x)
   SparseRowVec LegendreP(int i, SparseRowVec x)

**Parameters:**

* ``n``: The degree of the Legendre polynomial. Must be a non-negative integer.
* ``x``: The point at which to evaluate the Legendre polynomial. Can be any real number, but orthogonality properties hold on [-1, 1].

**Returns:**

A scalar point or points in an array or matrix form representing the value of the nth Legendre polynomial evaluated at x.
Returns NaN if n is negative or if computation fails.

.. admonition:: Example

   Calculate the first few Legendre polynomials at x = 0.5:
   
   .. code-block:: csharp
   
      // Define the evaluation point
      double x = 0.5;
      
      // Calculate the first few Legendre polynomials
      double P0 = LegendreP(0, x);  // P_0(x) = 1
      double P1 = LegendreP(1, x);  // P_1(x) = x
      double P2 = LegendreP(2, x);  // P_2(x) = (3x² - 1)/2
      double P3 = LegendreP(3, x);  // P_3(x) = (5x³ - 3x)/2
      double P4 = LegendreP(4, x);  // P_4(x) = (35x⁴ - 30x² + 3)/8
      
      // Output the results
      Console.WriteLine($"Legendre polynomials evaluated at x = {x}:");
      Console.WriteLine($"P_0({x}) = {P0}");
      Console.WriteLine($"P_1({x}) = {P1}");
      Console.WriteLine($"P_2({x}) = {P2}");
      Console.WriteLine($"P_3({x}) = {P3}");
      Console.WriteLine($"P_4({x}) = {P4}");
   
   

Ouput

   
   .. code-block::
   
      Legendre polynomials evaluated at x = 0.5:
      P_0(0.5) = 1
      P_1(0.5) = 0.5
      P_2(0.5) = -0.125
      P_3(0.5) = -0.4375
      P_4(0.5) = -0.2890625
   
.. admonition:: Example

   Verify the recurrence relation for Legendre polynomials:
   
   .. code-block:: csharp
   
      // Test the recurrence relation: (n+1)P_{n+1}(x) = (2n+1)xP_n(x) - nP_{n-1}(x)
      double x = 0.8;
      int n = 3;
      
      // Calculate polynomials directly
      double Pn_1 = LegendreP(n - 1, x);  // P_2(x)
      double Pn = LegendreP(n, x);        // P_3(x)
      double Pn_plus1 = LegendreP(n + 1, x);  // P_4(x)
      
      // Calculate P_{n+1} using recurrence relation
      double recurrenceResult = ((2 * n + 1) * x * Pn - n * Pn_1) / (n + 1);
      
      // Output the results
      Console.WriteLine($"Recurrence relation verification at x = {x}:");
      Console.WriteLine($"P_{n-1}({x}) = P_2({x}) = {Pn_1}");
      Console.WriteLine($"P_{n}({x}) = P_3({x}) = {Pn}");
      Console.WriteLine($"P_{n+1}({x}) = P_4({x}) = {Pn_plus1}");
      Console.WriteLine($"Recurrence formula: [{(2*n+1)}x*P_3(x) - {n}*P_2(x)]/{n+1} = {recurrenceResult}");
      Console.WriteLine($"Recurrence relation satisfied: {Abs(Pn_plus1 - recurrenceResult) < 1e-14}");
   
   

Ouput

   
   .. code-block::
   
      Recurrence relation verification at x = 0.8:
      P_2(0.8) = P_2(0.8) = 0.4600000000000002
      P_3(0.8) = P_3(0.8) = 0.08000000000000022
      P_4(0.8) = P_4(0.8) = -0.23299999999999982
      Recurrence formula: [7x*P_3(x) - 3*P_2(x)]/4 = -0.23299999999999982
      Recurrence relation satisfied: True
   
