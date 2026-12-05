Bireduce
========

Performs bidiagonal reduction of a matrix, decomposing it into the form A = U * B * V^T where B is a bidiagonal matrix.
This function computes the bidiagonal decomposition using Householder transformations, where U and V are orthogonal matrices
and B is an upper bidiagonal matrix (non-zero elements only on the main diagonal and superdiagonal).
The bidiagonal reduction is a key step in computing the Singular Value Decomposition (SVD) of a matrix.

.. code-block:: csharp

(Matrix U, Matrix B, Matrix V) Bireduce(Matrix A)
(SparseMatrix U, SparseMatrix B, SparseMatrix V) Bireduce(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input matrix to be reduced to bidiagonal form. Can be any m×n matrix with m ≥ n for optimal performance.

**Returns:**

A tuple containing three matrices:
- U: An m×m orthogonal matrix (left transformation matrix)
- B: An m×n bidiagonal matrix with non-zero elements only on the main diagonal and superdiagonal
- V: An n×n orthogonal matrix (right transformation matrix)
The original matrix A can be reconstructed as A = U * B * V^T.

.. admonition:: Example

   Perform bidiagonal reduction on a 3×3 matrix:
   
   .. code-block:: csharp
   
      // Create a 3×3 matrix
      Matrix A = new double[,] {
          {1, 2, 3},
          {4, 5, 6},
          {7, 8, 9}
      };
      
      // Perform bidiagonal reduction
      var (U, B, V) = Bireduce(A);
      
      // Output the results
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Left orthogonal matrix U:");
      Console.WriteLine(U);
      Console.WriteLine("Bidiagonal matrix B:");
      Console.WriteLine(B);
      Console.WriteLine("Right orthogonal matrix V:");
      Console.WriteLine(V);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Left orthogonal matrix U:
      
        -0.1231    0.9045    0.4082
        -0.4924    0.3015   -0.8165
        -0.8616   -0.3015    0.4082
      
      Bidiagonal matrix B:
      
        -8.1240   14.6598    0.0000
        -0.0000   -1.9595    0.5013
        -0.0000   -0.0000    0.0000
      
      Right orthogonal matrix V:
      
         1.0000    0.0000    0.0000
         0.0000   -0.6549   -0.7557
         0.0000   -0.7557    0.6549
      
.. admonition:: Example

   Perform bidiagonal reduction on a rectangular 4×3 matrix:
   
   .. code-block:: csharp
   
      // Create a 4×3 rectangular matrix
      Matrix A = new double[,] {
          {1, 2, 1},
          {3, 4, 2},
          {5, 6, 3},
          {7, 8, 4}
      };
      
      // Perform bidiagonal reduction
      var (U, B, V) = Bireduce(A);
      
      // Verify reconstruction: A_reconstructed = U * B * V^T
      Matrix A_reconstructed = U * B * V.Transpose();
      
      // Output the results
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Bidiagonal matrix B:");
      Console.WriteLine(B);
      Console.WriteLine("Reconstructed matrix A:");
      Console.WriteLine(A_reconstructed);
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 14: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)
   
