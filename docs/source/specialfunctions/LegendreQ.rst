LegendreQ
=========

Computes the Legendre function of the second kind (also known as Legendre Q function) of degree n at point x.
The Legendre Q function is the second linearly independent solution to Legendre's differential equation and is used in engineering applications involving spherical coordinates and potential theory.

.. code-block:: csharp

   double LegendreQ(int n, double x)
   Complex LegendreQ(int n, Complex x)
   Matrix LegendreQ(int i, Matrix x)
   ColVec LegendreQ(int i, ColVec x)
   RowVec LegendreQ(int i, RowVec x)
   SparseMatrix LegendreQ(int i, SparseMatrix x)
   SparseColVec LegendreQ(int i, SparseColVec x)
   SparseRowVec LegendreQ(int i, SparseRowVec x)

**Parameters:**

* ``n``: The degree (order) of the Legendre Q function. Must be a non-negative integer (n >= 0).
* ``x``: The argument at which to evaluate the Legendre Q function. Must satisfy |x| > 1 for real-valued results, as the function has singularities at x = ±1.

**Returns:**

The value of the Legendre Q function of degree n evaluated at x. Returns a double-precision floating-point number or one-dimensional or two-dimensional array.

.. admonition:: Example

   Compute the Legendre Q function of degree 0 at x = 2.0:
   
   .. code-block:: csharp
   
      // Define the degree and argument
      int n = 0;
      double x = 2.0;
      
      // Calculate the Legendre Q function
      double result = LegendreQ(n, x);
      
      // Output the result
      Console.WriteLine($"Q_0(2.0) = {result});
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 9: Unterminated string literal
      Line 9: ) expected
   
.. admonition:: Example

   Compute the Legendre Q function of degree 2 at x = 1.5:
   
   .. code-block:: csharp
   
      // Define the degree and argument
      int n = 2;
      double x = 1.5;
      
      // Calculate the Legendre Q function
      double result = LegendreQ(n, x);
      
      // Output the result
      Console.WriteLine($"Q_2(1.5) = {result});
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 9: Unterminated string literal
      Line 9: ) expected
   
.. admonition:: Example

   Compare Legendre Q functions of different degrees at x = 3.0:
   
   .. code-block:: csharp
   
      // Define the argument
      double x = 3.0;
      
      // Calculate Legendre Q functions for degrees 0, 1, and 2
      double q0 = LegendreQ(0, x);
      double q1 = LegendreQ(1, x);
      double q2 = LegendreQ(2, x);
      
      // Output the results
      Console.WriteLine($"Q_0(3.0) = {q0}");
      Console.WriteLine($"Q_1(3.0) = {q1}");
      Console.WriteLine($"Q_2(3.0) = {q2}");
   
   

Ouput

   
   .. code-block::
   
      Q_0(3.0) = NaN
      Q_1(3.0) = NaN
      Q_2(3.0) = NaN
   
