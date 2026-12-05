Tril
====

Extracts the lower triangular part of a matrix, setting all elements above the main diagonal to zero.
This function returns a new matrix where A[i,j] = original A[i,j] if i ≥ j, and A[i,j] = 0 if i < j.
The main diagonal and all elements below it are preserved from the original matrix.

.. code-block:: csharp

Matrix Tril(Matrix A)
SparseMatrix Tril(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input matrix from which to extract the lower triangular part. Can be any m×n matrix (not necessarily square).

**Returns:**

A new matrix of the same dimensions as the input matrix A, containing the lower triangular part of A with all elements above the main diagonal set to zero.

.. admonition:: Example

   Extract the lower triangular part of a 3×3 matrix:
   
   .. code-block:: csharp
   
      // Create a 3×3 matrix
      Matrix A = new double[,] {
          {1, 2, 3},
          {4, 5, 6},
          {7, 8, 9}
      };
      
      // Extract lower triangular part
      Matrix result = Tril(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Lower triangular part:");
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Lower triangular part:
      
       1   0   0 
       4   5   0 
       7   8   9 
      
.. admonition:: Example

   Extract the lower triangular part of a rectangular 3×4 matrix:
   
   .. code-block:: csharp
   
      // Create a 3×4 rectangular matrix
      Matrix A = new double[,] {
          {1, 2, 3, 4},
          {5, 6, 7, 8},
          {9, 10, 11, 12}
      };
      
      // Extract lower triangular part
      Matrix result = Tril(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Lower triangular part:");
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3   4 
       5   6   7   8 
       9  10  11  12 
      
      Lower triangular part:
      
       1   0   0   0 
       5   6   0   0 
       9  10  11   0 
      
