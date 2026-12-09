ChebyshevU
==========

Computes the Chebyshev polynomial of the second kind of degree n evaluated at x.
This method returns the value of the nth Chebyshev polynomial U_n(x) at the specified point.
Chebyshev polynomials of the second kind are defined by U_n(cos(θ)) = sin((n+1)θ)/sin(θ) and
satisfy the recurrence relation U_0(x) = 1, U_1(x) = 2x, U_n(x) = 2xU_{n-1}(x) - U_{n-2}(x).

.. code-block:: csharp

   double ChebyshevU(int n, double x)
   Complex ChebyshevU(int n, Complex x)
   Matrix ChebyshevU(int i, Matrix x)
   ColVec ChebyshevU(int i, ColVec x)
   RowVec ChebyshevU(int i, RowVec x)
   SparseMatrix ChebyshevU(int i, SparseMatrix x)
   SparseColVec ChebyshevU(int i, SparseColVec x)
   SparseRowVec ChebyshevU(int i, SparseRowVec x)

**Parameters:**

* ``n``: The degree of the Chebyshev polynomial of the second kind. Must be a non-negative integer.
* ``x``: The point at which to evaluate the Chebyshev polynomial. Typically in the range [-1, 1] for optimal numerical properties.

**Returns:**

A Scaler point or points in an array or matrix form representing the value of the nth Chebyshev polynomial of the second kind evaluated at x.
Returns NaN if n is negative or if computation fails.

.. admonition:: Example

   Calculate the first few Chebyshev polynomials of the second kind at x = 0.5:
   
   .. code-block:: csharp
   
      // Define the evaluation point
      double x = 0.5;
      
      // Calculate the first few Chebyshev polynomials of the second kind
      double U0 = ChebyshevU(0, x);  // U_0(x) = 1
      double U1 = ChebyshevU(1, x);  // U_1(x) = 2x
      double U2 = ChebyshevU(2, x);  // U_2(x) = 4x² - 1
      double U3 = ChebyshevU(3, x);  // U_3(x) = 8x³ - 4x
      
      // Output the results
      Console.WriteLine($"Chebyshev polynomials of the second kind at x = {x}:");
      Console.WriteLine($"U_0({x}) = {U0}");
      Console.WriteLine($"U_1({x}) = {U1}");
      Console.WriteLine($"U_2({x}) = {U2}");
      Console.WriteLine($"U_3({x}) = {U3}");
   
   

Ouput

   
   .. code-block::
   
      Chebyshev polynomials of the second kind at x = 0.5:
      U_0(0.5) = 1
      U_1(0.5) = 1
      U_2(0.5) = 0
      U_3(0.5) = -1
   
