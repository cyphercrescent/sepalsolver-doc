Lu
==

Performs LU decomposition with partial pivoting on a matrix, decomposing it into the form P * A = L * U where L is lower triangular, U is upper triangular, and P is a permutation matrix.
This function computes the LU factorization using Gaussian elimination with partial pivoting for numerical stability.
L is a lower triangular matrix with ones on the diagonal, U is an upper triangular matrix, and P represents row permutations applied during the decomposition.
The LU decomposition is fundamental for solving linear systems, computing determinants, and matrix inversion.

.. code-block:: csharp

(Matrix L, Matrix U, PermIndexer P) Lu(Matrix A)
(SparseMatrix L, SparseMatrix U, PermIndexer P) Lu(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input matrix to be decomposed. Must be a square n×n matrix for complete LU decomposition.

**Returns:**

A tuple containing three components:
- L: An n×n lower triangular matrix with ones on the main diagonal and zeros above the diagonal
- U: An n×n upper triangular matrix with zeros below the main diagonal
- P: A PermIndexer object representing the permutation matrix used for partial pivoting
The original matrix A can be reconstructed as A = P^(-1) * L * U or equivalently P * A = L * U.

.. admonition:: Example

   Perform LU decomposition on a 3×3 matrix:
   
   .. code-block:: csharp
   
      // Create a 3×3 matrix
      Matrix A = new double[,] {
          {2, 1, 3},
          {4, 5, 6},
          {1, 2, 1}
      };
      
      // Perform LU decomposition
      var (L, U, P) = Lu(A);
      
      // Output the results
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Lower triangular matrix L:");
      Console.WriteLine(L);
      Console.WriteLine("Upper triangular matrix U:");
      Console.WriteLine(U);
      Console.WriteLine("Permutation indexer P:");
      Console.WriteLine(P);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       2   1   3 
       4   5   6 
       1   2   1 
      
      Lower triangular matrix L:
      
         1.0000    0.0000    0.0000
         0.5000    1.0000    0.0000
         0.2500   -0.5000    1.0000
      
      Upper triangular matrix U:
      
         4.0000    5.0000    6.0000
         0.0000   -1.5000    0.0000
         0.0000    0.0000   -0.5000
      
      Permutation indexer P:
      1,	0,	2
   
.. admonition:: Example

   Perform LU decomposition and verify reconstruction:
   
   .. code-block:: csharp
   
      // Create a 4×4 matrix
      Matrix A = new Matrix(new double[,] {
          {1, 2, 3, 4},
          {5, 6, 7, 8},
          {9, 10, 11, 12},
          {13, 14, 15, 16}
      });
      
      // Perform LU decomposition
      var (L, U, P) = Lu(A);
      
      // Reconstruct the permuted matrix: PA = L * U
      Matrix PA = P.ApplyToRows(A);
      Matrix LU = L * U;
      
      // Output the results
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("L * U reconstruction:");
      Console.WriteLine(LU);
      Console.WriteLine("P * A (permuted A):");
      Console.WriteLine(PA);
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 14: 'PermIndexer' does not contain a definition for 'ApplyToRows' and no accessible extension method 'ApplyToRows' accepting a first argument of type 'PermIndexer' could be found (are you missing a using directive or an assembly reference?)
   
