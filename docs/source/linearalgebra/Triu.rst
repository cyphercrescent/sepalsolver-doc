Triu
====

Extracts the upper triangular part of a matrix, setting all elements below the main diagonal to zero.
This function returns a new matrix where A[i,j] = original A[i,j] if i ≤ j, and A[i,j] = 0 if i > j.
The main diagonal and all elements above it are preserved from the original matrix.

.. code-block:: csharp

Matrix Triu(Matrix A)
SparseMatrix Triu(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input matrix from which to extract the upper triangular part. Can be any m×n matrix (not necessarily square).

**Returns:**

A new matrix of the same dimensions as the input matrix A, containing the upper triangular part of A with all elements below the main diagonal set to zero.

.. admonition:: Example

   Extract the upper triangular part of a 3×3 matrix:
   
   .. code-block:: csharp
   
      // Create a 3×3 matrix
      Matrix A = new double[,] {
          {1, 2, 3},
          {4, 5, 6},
          {7, 8, 9}
      };
      
      // Extract upper triangular part
      Matrix result = Triu(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Upper triangular part:");
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Upper triangular part:
      
       1   2   3 
       0   5   6 
       0   0   9 
      
.. admonition:: Example

   Extract the upper triangular part of a rectangular 4×3 matrix:
   
   .. code-block:: csharp
   
      // Create a 4×3 rectangular matrix
      Matrix A = new double[,] {
          {1, 2, 3},
          {4, 5, 6},
          {7, 8, 9},
          {10, 11, 12}
      };
      
      // Extract upper triangular part
      Matrix result = Triu(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Upper triangular part:");
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      10  11  12 
      
      Upper triangular part:
      
       1   2   3 
       0   5   6 
       0   0   9 
       0   0   0 
      
