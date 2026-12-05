Trireduce
=========

Performs tridiagonal reduction of a symmetric matrix, decomposing it into the form A = U * T * U^T where T is a tridiagonal matrix.
This function computes the tridiagonal decomposition using Householder transformations, where U is an orthogonal matrix
and T is a symmetric tridiagonal matrix (non-zero elements only on the main diagonal and adjacent diagonals).
The tridiagonal reduction is a key step in computing eigenvalues and eigenvectors of symmetric matrices efficiently.

.. code-block:: csharp

(Matrix U, Matrix T, Matrix V) Trireduce(Matrix A)
(SparseMatrix U, SparseMatrix T, SparseMatrix V) Trireduce(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input matrix to be reduced to tridiagonal form. Must be a symmetric n×n matrix for optimal results.

**Returns:**

A tuple containing three matrices:
- U: An n×n orthogonal matrix (transformation matrix)
- T: An n×n symmetric tridiagonal matrix with non-zero elements only on the main diagonal and adjacent diagonals
- V: An n×n orthogonal matrix (equal to U^T for symmetric input)
The original matrix A can be reconstructed as A = U * T * U^T.

.. admonition:: Example

   Perform tridiagonal reduction on a 3×3 symmetric matrix:
   
   .. code-block:: csharp
   
      // Create a 3×3 symmetric matrix
      Matrix A = new double[,] {
          {4, 1, 2},
          {1, 3, 1},
          {2, 1, 5}
      };
      
      // Perform tridiagonal reduction
      var (U, T, V) = Trireduce(A);
      
      // Output the results
      Console.WriteLine("Original symmetric matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Orthogonal matrix U:");
      Console.WriteLine(U);
      Console.WriteLine("Tridiagonal matrix T:");
      Console.WriteLine(T);
      Console.WriteLine("Orthogonal matrix V:");
      Console.WriteLine(V);
   
   

Ouput

   
   .. code-block::
   
      Original symmetric matrix A:
      
       4   1   2 
       1   3   1 
       2   1   5 
      
      Orthogonal matrix U:
      
         1.0000    0.0000    0.0000
         0.0000   -0.4472   -0.8944
         0.0000   -0.8944    0.4472
      
      Tridiagonal matrix T:
      
         4.0000   -2.2361    0.0000
        -2.2361    5.4000   -0.2000
         0.0000   -0.2000    2.6000
      
      Orthogonal matrix V:
      
         1.0000    0.0000    0.0000
         0.0000   -0.4472   -0.8944
         0.0000   -0.8944    0.4472
      
.. admonition:: Example

   Perform tridiagonal reduction on a 4×4 symmetric matrix and verify reconstruction:
   
   .. code-block:: csharp
   
      // Create a 4×4 symmetric matrix
      Matrix A = new double[,] {
          {2, 1, 0, 1},
          {1, 3, 1, 0},
          {0, 1, 2, 1},
          {1, 0, 1, 4}
      };
      
      // Perform tridiagonal reduction
      var (U, T, V) = Trireduce(A);
      
      // Verify reconstruction: A_reconstructed = U * T * U^T
      Matrix A_reconstructed = U * T * U.Transpose();
      
      // Output the results
      Console.WriteLine("Original symmetric matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Tridiagonal matrix T:");
      Console.WriteLine(T);
      Console.WriteLine("Reconstructed matrix A:");
      Console.WriteLine(A_reconstructed);
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 14: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)
   
