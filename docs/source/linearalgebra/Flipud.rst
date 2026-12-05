Flipud
======

Flips a matrix vertically (up-down), reversing the order of rows while preserving the order of columns.
This function returns a new matrix where the first row becomes the last row, the second row becomes the second-to-last row, and so on.
For a matrix A with m rows, the element A[i,j] becomes A[m-1-i,j] in the flipped matrix.

.. code-block:: csharp

Matrix Flipud(Matrix A)
SparseMatrix Flipud(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input matrix to be flipped vertically. Can be any m×n matrix or column vector.

**Returns:**

A new matrix of the same dimensions as the input matrix A, with rows in reverse order (vertically flipped).

.. admonition:: Example

   Flip a 3×3 matrix vertically:
   
   .. code-block:: csharp
   
      // Create a 3×3 matrix
      Matrix A = new double[,] {
          {1, 2, 3},
          {4, 5, 6},
          {7, 8, 9}
      };
      
      // Flip matrix vertically
      Matrix result = Flipud(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Vertically flipped matrix:");
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Vertically flipped matrix:
      
       7   8   9 
       4   5   6 
       1   2   3 
      
.. admonition:: Example

   Flip a rectangular 4×2 matrix vertically:
   
   .. code-block:: csharp
   
      // Create a 4×2 rectangular matrix
      Matrix A = new double[,] {
          {1, 2},
          {3, 4},
          {5, 6},
          {7, 8}
      };
      
      // Flip matrix vertically
      Matrix result = Flipud(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Vertically flipped matrix:");
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2 
       3   4 
       5   6 
       7   8 
      
      Vertically flipped matrix:
      
       7   8 
       5   6 
       3   4 
       1   2 
      
