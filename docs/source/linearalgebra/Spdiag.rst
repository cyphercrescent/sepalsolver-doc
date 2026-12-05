Spdiag
======

Extracts the k-th diagonal from a sparse matrix and returns it as a sparse column vector.
This function efficiently extracts diagonal elements from sparse matrices, where k=0 represents the main diagonal,
k>0 represents superdiagonals (above main diagonal), and k<0 represents subdiagonals (below main diagonal).
Only non-zero elements are stored in the resulting sparse column vector, making it memory-efficient for large sparse matrices.

.. code-block:: csharp

SparseColVec Spdiag(SparseMatrix A, int k = 0)
SparseMatrix Spdiag(ColVec A, int k = 0)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input sparse matrix from which to extract the diagonal. Can be any m×n sparse matrix.
* ``k``: The diagonal offset. Default value is 0 (main diagonal). Positive values extract superdiagonals, negative values extract subdiagonals.
  For an m×n matrix, valid range is -(m-1) ≤ k ≤ (n-1).

**Returns:**

A sparse column vector containing the elements of the k-th diagonal. The length of the vector is min(m, n-k) for k≥0 or min(m+k, n) for k<0.
Only non-zero elements are stored in the sparse representation.

.. admonition:: Example

   Extract the main diagonal from a 4×4 sparse matrix:
   
   .. code-block:: csharp
   
      // Create a 4×4 sparse matrix
      SparseMatrix A = new SparseMatrix(4, 4);
      A[0, 0] = 1.0;
      A[1, 1] = 2.0;
      A[2, 2] = 3.0;
      A[3, 3] = 4.0;
      A[0, 2] = 5.0;
      A[1, 3] = 6.0;
      
      // Extract main diagonal (k=0)
      SparseColVec mainDiag = Spdiag(A, 0);
      
      // Output the results
      Console.WriteLine("Sparse matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Main diagonal (k=0):");
      Console.WriteLine(mainDiag);
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 3: 'SparseMatrix' does not contain a constructor that takes 2 arguments
   
.. admonition:: Example

   Extract different diagonals from a sparse matrix:
   
   .. code-block:: csharp
   
      // Create a 5×5 sparse matrix with various non-zero elements
      SparseMatrix A = new SparseMatrix(5, 5);
      A[0, 0] = 1.0; A[0, 1] = 2.0; A[0, 2] = 3.0;
      A[1, 1] = 4.0; A[1, 2] = 5.0; A[1, 3] = 6.0;
      A[2, 0] = 7.0; A[2, 2] = 8.0; A[2, 3] = 9.0;
      A[3, 1] = 10.0; A[3, 3] = 11.0; A[3, 4] = 12.0;
      A[4, 2] = 13.0; A[4, 4] = 14.0;
      
      // Extract different diagonals
      SparseColVec superDiag = Spdiag(A, 1);  // First superdiagonal
      SparseColVec mainDiag = Spdiag(A, 0);   // Main diagonal
      SparseColVec subDiag = Spdiag(A, -1);   // First subdiagonal
      
      // Output the results
      Console.WriteLine("Sparse matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Superdiagonal (k=1):");
      Console.WriteLine(superDiag);
      Console.WriteLine("Main diagonal (k=0):");
      Console.WriteLine(mainDiag);
      Console.WriteLine("Subdiagonal (k=-1):");
      Console.WriteLine(subDiag);
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 3: 'SparseMatrix' does not contain a constructor that takes 2 arguments
   
