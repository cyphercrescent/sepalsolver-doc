Chol
====

Computes the Cholesky decomposition of a positive definite matrix. The Cholesky decomposition factors a
symmetric positive definite matrix A into the product A = L * L^T, where L is a lower triangular matrix
with positive diagonal elements. This decomposition is unique and numerically stable for solving linear systems.

.. code-block:: csharp

   Matrix Chol(Matrix A)
   SparseMatrix Chol(SparseMatrix A)

**Parameters:**

* ``A``: A symmetric positive definite matrix to be decomposed. The matrix must be square, symmetric, and have all
  positive eigenvalues. If the matrix is not positive definite, the function may throw an exception or return
  an error depending on the overload used.

**Returns:**

The lower triangular Cholesky factor L such that A = L * L^T. The returned matrix has the same dimensions
as the input matrix A, with zeros in the upper triangular part.

.. admonition:: Example

   Compute the Cholesky decomposition of a 3x3 positive definite matrix:
   
   .. code-block:: csharp
   
      // Create a positive definite matrix
      Matrix A = new double[,] 
      {
          { 4,  2,  1   },
          { 2,  3,  0.5 },
          { 1,  0.5, 2  }
      };
      
      // Compute the Cholesky decomposition
      Matrix L = Chol(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A.ToString());
      Console.WriteLine("Cholesky factor L:");
      Console.WriteLine(L.ToString());
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
         4.0000    2.0000    1.0000
         2.0000    3.0000    0.5000
         1.0000    0.5000    2.0000
      
      Cholesky factor L:
      
         2.0000    0.0000    0.0000
         1.0000    1.4142    0.0000
         0.5000    0.0000    1.3229
      
.. admonition:: Example

   Verify the Cholesky decomposition by reconstructing the original matrix:
   
   .. code-block:: csharp
   
      // Create a positive definite matrix
      Matrix A = new double[,] {
          { 9,  3,  1 },
          { 3,  5,  1 },
          { 1,  1,  2 }
      };
      
      // Compute the Cholesky decomposition
      Matrix L = Chol(A);
      
      // Verify: A should equal L * L^T
      Matrix reconstructed = L * L.T;
      
      // Output the results
      Console.WriteLine("Cholesky factor L:");
      Console.WriteLine(L.ToString());
      Console.WriteLine("Reconstructed A = L * L^T:");
      Console.WriteLine(reconstructed.ToString());
   
   

Ouput

   
   .. code-block::
   
      Cholesky factor L:
      
         3.0000    0.0000    0.0000
         1.0000    2.0000    0.0000
         0.3333    0.3333    1.3333
      
      Reconstructed A = L * L^T:
      
         9.0000    3.0000    1.0000
         3.0000    5.0000    1.0000
         1.0000    1.0000    2.0000
      
