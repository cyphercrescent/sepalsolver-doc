ChebyshevT
==========

Computes the Chebyshev polynomial of the first kind of degree n evaluated at x.
This method returns the value of the nth Chebyshev polynomial T_n(x) at the specified point. Chebyshev polynomials of the first kind are defined by:
.math: 'T_n(cos(θ)) = cos(nθ)' and satisfy the recurrence relation:
.math: 'T_0(x) = 1,'
.math: 'T_1(x) = x,'
.math: 'T_n(x) = 2xT_{n-1}(x) - T_{n-2}(x)'

.. code-block:: csharp

   double ChebyshevT(int n, double x)
   Complex ChebyshevT(int n, Complex x)
   Matrix ChebyshevT(int i, Matrix x)
   ColVec ChebyshevT(int i, ColVec x)
   RowVec ChebyshevT(int i, RowVec x)
   SparseMatrix ChebyshevT(int i, SparseMatrix x)
   SparseColVec ChebyshevT(int i, SparseColVec x)
   SparseRowVec ChebyshevT(int i, SparseRowVec x)

**Parameters:**

* ``n``: The degree of the Chebyshev polynomial. Must be a non-negative integer.
* ``x``: The single point or points within array or matrix at which to evaluate the Chebyshev polynomial. Typically in the range [-1, 1] for optimal numerical properties.

**Returns:**

A scalar point of point in an array for matrix form representing the value of the nth Chebyshev polynomial of the first kind evaluated at x.
Returns NaN if n is negative or if computation fails.

.. admonition:: Example

   Calculate the first few Chebyshev polynomials at x = 0.5:
   
   .. code-block:: csharp
   
      // Define the evaluation point
      double x = 0.5;
      
      // Calculate the first few Chebyshev polynomials
      double T0 = ChebyshevT(0, x);  // T_0(x) = 1
      double T1 = ChebyshevT(1, x);  // T_1(x) = x
      double T2 = ChebyshevT(2, x);  // T_2(x) = 2x² - 1
      double T3 = ChebyshevT(3, x);  // T_3(x) = 4x³ - 3x
      
      // Output the results
      Console.WriteLine($"Chebyshev polynomials evaluated at x = {x}:");
      Console.WriteLine($"T_0({x}) = {T0}");
      Console.WriteLine($"T_1({x}) = {T1}");
      Console.WriteLine($"T_2({x}) = {T2}");
      Console.WriteLine($"T_3({x}) = {T3}");
   
   

Ouput

   
   .. code-block::
   
      Chebyshev polynomials evaluated at x = 0.5:
      T_0(0.5) = 1
      T_1(0.5) = 0.5
      T_2(0.5) = -0.5
      T_3(0.5) = -1
   
