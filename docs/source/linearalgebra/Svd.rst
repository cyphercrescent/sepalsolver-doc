Svd
===

Computes the Singular Value Decomposition (SVD) of a matrix A, where A = U * Σ * V^T.
SVD factorizes any m x n matrix into the product of an m x m orthogonal matrix U,
an m x n diagonal matrix Σ containing singular values, and the transpose of an n x n
orthogonal matrix V. SVD is a robust tool for data compression, noise reduction,
and solving ill-conditioned linear systems.

.. code-block:: csharp

(Matrix U, Vector S, Matrix V) Svd(Matrix A)
(SparseMatrix U, SparseMatrix S, SparseMatrix V) Svd(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input m x n matrix to be decomposed. Unlike Cholesky or LDLT, SVD does not
  require the matrix to be square, symmetric, or positive definite.

**Returns:**

A tuple containing:
- U: An m x m orthogonal matrix (columns are left-singular vectors).
- S: A vector containing the singular values in descending order.
- Vt: An n x n orthogonal matrix (rows are right-singular vectors, V^T).
Such that A = U * Diag(S) * Vt

.. admonition:: Example

   Decompose a non-square 3x2 matrix and verify the reconstruction:
   
   .. code-block:: csharp
   
      // Create a rectangular matrix
      Matrix A = new double[,] 
      {
          {1, 2},
          {3, 4},
          {5, 6}
      };
      // Compute the SVD
      var (U, S, V) = Svd(A);
      
      // Output the results
      Console.WriteLine($"Original matrix A: {A}");
      
      Console.WriteLine($"Matrix U: {U}");
      Console.WriteLine($"Matrix S: {S}");
      Console.WriteLine($"Matrix V: {V}");
      
      // Verify the decomposition
      Matrix reconstructed = U * S * V.T;
      Console.WriteLine($"Reconstructed A = U * Σ * V^T: {reconstructed}");
   
   

Ouput

   
   .. code-block::
   
      Original matrix A: 
       1   2 
       3   4 
       5   6 
      
      Matrix U: 
         0.2298   -0.8835    0.4082
         0.5247   -0.2408   -0.8165
         0.8196    0.4019    0.4082
      
      Matrix S: 
         9.5255    0.0000
        -0.0000   -0.5143
         0.0000    0.0000
      
      Matrix V: 
         0.6196   -0.7849
         0.7849    0.6196
      
      Reconstructed A = U * Σ * V^T: 
         1.0000    2.0000
         3.0000    4.0000
         5.0000    6.0000
      
.. admonition:: Example

   Use SVD for Low-Rank Approximation (Data Compression):
   
   .. code-block:: csharp
   
      // Define a matrix with redundant information
      Matrix A = new double[,]
      {
          {10, 20, 30},
          {11, 21, 31},
          {10, 20, 30}
      };
      
      // Compute SVD
      var (U, S, V) = Svd(A);
      
      // Truncate: Keep only the largest singular value
      double[] S_truncated = [S[0], 0, 0];
      Matrix Sigma_k = Diag(S_truncated);
      
      // Reconstruct low-rank approximation
      Matrix Ak = U * Sigma_k * V.T;
      
      Console.WriteLine($"Rank-1 Approximation Ak:\n{Ak}");
   
   

Ouput

   
   .. code-block::
   
      Rank-1 Approximation Ak:
      
        10.1927   20.0476   29.9024
        10.6305   20.9088   31.1871
        10.1927   20.0476   29.9024
      
