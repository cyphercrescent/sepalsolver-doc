Compan
======

Computes the companion matrix of a polynomial.
This method takes the coefficients of a polynomial in descending order of powers and returns a square matrix whose eigenvalues are the roots of that polynomial.
For a polynomial with N coefficients (degree N - 1), the result is an (N - 1) by (N - 1) matrix whose first row is -A[1..] / A[0], with ones on the subdiagonal and zeros elsewhere.

.. code-block:: csharp

   Matrix Compan(double[] A)

**Parameters:**

* ``A``: The polynomial coefficients in descending order of powers, so that A[0] is the coefficient of the highest power.
  The leading coefficient A[0] must not be zero, and the array must contain at least three elements.

**Returns:**

A square Matrix of size (A.Length - 1) by (A.Length - 1).
Its first row contains the values -A[1] / A[0], -A[2] / A[0], ..., -A[N-1] / A[0], its subdiagonal contains ones, and all other entries are zero.

.. admonition:: Example

   Compute the companion matrix of the polynomial x³ - 6x² + 11x - 6:
   
   .. code-block:: csharp
   
      // Define the coefficients in descending order of powers
      double[] p = { 1, -6, 11, -6 };
      
      // Compute the companion matrix
      Matrix C = Compan(p);
      
      // Output the result
      Console.WriteLine($"The companion matrix is: {C}");   // {{6, -11, 6}, {1, 0, 0}, {0, 1, 0}}
   
   

Ouput

   
   .. code-block::
   
      The companion matrix is: 
       6  -11  6 
       1   0   0 
       0   1   0 
      
.. admonition:: Example

   Find the roots of a polynomial as the eigenvalues of its companion matrix:
   
   .. code-block:: csharp
   
      // Polynomial x³ - 6x² + 11x - 6 has the roots 1, 2 and 3
      double[] p = { 1, -6, 11, -6 };
      
      // Build the companion matrix
      Matrix C = Compan(p);
      
      // The eigenvalues of C are the roots of the polynomial
      // (use your eigenvalue method here, for example Eig(C))
   
